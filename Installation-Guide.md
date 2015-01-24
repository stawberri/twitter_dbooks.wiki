In this installation guide, you'll learn how to make your very own @_dbooks bot with very little prior experience required! I say very little because it's not entirely true you don't need any prior experience--I won't be teaching you how to open new tabs, fill out forms, and go to different links, for instance.

To create your own @_dbooks bot, you'll need a browser that can load multiple tabs (or windows, at least) and some kind of text editor.

## Getting Started

To start off, open this pretty purple link in a new tab. You can also find one in @_dbooks's main [README.md](https://github.com/Stawberri/twitter_dbooks/blob/master/README.md), but here it is so you don't have to go there!

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https%3A%2F%2Fgithub.com%2FStawberri%2Ftwitter_dbooks%2Ftree%2Furgh)

Once you do, you'll find yourself on a page that asks you for three things.

### App Name

As the page states, this is completely optional. It doesn't matter what you type here, as long as it isn't already taken. I could be wrong, but I don't think anyone will be able to see this unless you show them. you can change it later.

### Region
This is where Heroku will host your app. I don't know much about this, but I don't think it really makes much of a difference.

### Env: DBOOKS
This is where your bot's settings will go! You might notice that this is a rather small box, and you do have quite some stuff you'll be typing into it, which is why you need a text editor to set up your new bot. You'll type your settings into that, and then copy and paste them into this box!

Before you can start setting your bot, you'll need to learn how this setting box works. You will type your settings in the form of space-separated %tags, like this:

```
%tag1:a %tag2:fancy %tag3:bot
```

If you want to set up multiple bots, you would separate these groups of settings with a comma:

```
%tag1:here's %tag2:bot %tag3:one, %tag1:and %tag2:bot %tag3:two
```

There are two types of %tags you'll be putting into these settings. The first type are simply called %tags, and their format is pretty simple:

```
%name
```

These tags are true/false settings, and they pretty much work like a checkbox on a form. If you put them into your settings, it's like you're turning on that setting. If you leave it out, you're turning it off.

The other type of tags are %metatags, and they have colons in them. They take this format:

```
%name:value
```

Not all settings can be expressed with just true/false, or yes/no settings. Sometimes, you'll need to give extra information. That's where %metatags come in. Just like normal %tags, they have a name, but they also have a colon and a value that follows it.

Here's a simple example of how tags work:

```
%owner:stawbewwi %no_deleted %every:9m
```

This would set your bot's `%owner` setting to `stawbewwi`, turn on its `%no_deleted` setting, and set its `%every` setting to `9m`. Note that these didn't have to be any particular order. They could have been in any order and still worked.

## Twitter

Now that you understand how %tags work, you're going to make some to teach your bot how to log in! First, you should [make a new Twitter account](https://twitter.com/signup) for your new bot if you haven't already. It wouldn't be a very good idea to have your Twitter bot tweet from your own Twitter account, because you might end up in little tweeting wars fighting over who gets to tweet!

Next, head over to [Twitter's Apps site](https://twitter.com/login?redirect_after_login=https%3A//apps.twitter.com/), log in if you need to, and ensure that you're logged into your bot's Twitter account by glancing at your super cute/pretty/cool/whatever avatar in your browser window's top right.

Once you're sure you're not working off of the wrong Twitter account, look back at the center of the page you're on. Do you already have a Twitter App you're planning to use for your bot?

* [Yes, I do.](#existing-twitter-app)
* [Nope, not yet.](#new-twitter-app)

### Existing Twitter App

You already have an existing Twitter App? If this is because you're updating or reinstalling from another copy of @_dbooks, please read my section about [deleting your Heroku app](#deleting-your-app), because you shouldn't run two copies of @_dbooks on the same bot at the same time.

Otherwise, skim through my directions about new Twitter Apps until you figure out what to do with the keys and secrets you probably already know how to find.

### New Twitter App

## Heroku Settings

### Deleting Your App