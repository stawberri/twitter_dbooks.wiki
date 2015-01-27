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

Otherwise, skim through my directions about new Twitter Apps (in this next section) until you figure out what to do with the keys and secrets you probably already know how to find.

### New Twitter App

Once you have a new Twitter account all registered and stuff, head over to [Twitter's Application Management page](https://apps.twitter.com/) to [create a new app](https://apps.twitter.com/app/new) (or find an existing one). Don't worry too much about what you put into those boxes, because they're mainly for apps that are for other people to use. You're just making an app for a bot to use. For example, if you don't have a Website to type into Website, just type in `http://twitter.com/`.

You should end up on your new Twitter App's Details page. Head over to its "Permissions" tab. Go ahead and set it to "Read, Write, and Access direct messages," to give your app lotsa permissions. That's one of the reasons why you should have made a new account for your bot! Make sure you save your settings. Your bot can't do anything if it can only read timelines!

![Twitter Permissions](https://cloud.githubusercontent.com/assets/9897819/5621066/99dd26f6-94e6-11e4-8376-a99a7f43a49c.jpg)

Now head over to your app's "Keys and Access Tokens" tab. You should see two rows of random characters that you can use to fill out part of your Heroku deployment form now! Just copy your Consumer Key and Secret and use them to fill out `%twitter_key:` and `%twitter_secret:`, in your settings.

Scroll down a bit to "Your Access Token" and click "Create my Access Token" if you need to. Ensure that your "Access Level" says that your app can write (at least), and then copy your Access Token and Secret over to `%twitter_token` and `%twitter_token_secret`, respectively! If your access token does not have a write access level, you'll need to make sure your permissions are set correctly, and then click on "Regenerate My Access Token and Token Secret" to update your access token.

Note that you can't *just* edit your app's permissions. You also need to regenerate your access token afterward. If this wasn't the case, then bad guys could ask you to allow their apps to read your tweets, and then once you do so, they can secretly change their apps to be able to tweet on your behalf. You wouldn't want that!

![Twitter Settings](https://cloud.githubusercontent.com/assets/9897819/5625719/397b7e3a-9535-11e4-9603-f8b6d5ad8d9a.jpg)

## Danbooru Login Settings

Well, now that you're done with your Twitter settings, it's time to tell your bot where to get pictures from! @_dbooks was made with Danbooru in mind, but it also has some limited support for Gelbooru and websites based on its APIs (like Safebooru)!

So, which would you like your bot to use?

* [Danbooru](#using-danbooru)
  - **The site @_dbooks was built for**
  - **More powerful search metatags**
  - **Enabled by default**
  - *Only supports a limited number of tags per search*
  - *API request limit*

* [Gelbooru API](#using-gelbooru)
  - **Is also safebooru's api**
  - **Unlimited search tags**
  - **Unlimited API requests (as far as I know)**
  - *Tweet output isn't as polished*

### Using Danbooru

If you don't want to log in and you're okay with only being able to search for two tags, you're done! You can just skip ahead to [starting your app](#starting-your-app)!

Being logged in is entirely optional, but even basic accounts have a greatly increased API request cap over non-logged in accounts! Basically, for your image tweeting bot to work, it'll have to go and look at Danbooru a lot (multiple times just to tweet one picture). Each time it looks at Danbooru, it uses up one "request." If your bot looks at Danbooru too many times in a really short timeframe, Danbooru will get embarrassed and refuse to let your bot look at it any more for a while! If you have an account, though, Danbooru will feel more familiar around your bot and be glad to let it look at it more!

After you [sign up for Danbooru](https://danbooru.donmai.us/users/new), just set `%danbooru_login:` to your login name and then head over to your profile. You'll find your "API Key" somewhere on there, and then you can set `%danbooru_api_key:` to match it!

Oh, and just in case you might use your account more later on, you might want to remember ***not*** to use the same login name on Danbooru as you do elsewhere, unless you're an exhibitionist!

Filled out those two things? Great! It's time to [get your bot running](#starting-your-app)!

### Using Gelbooru

## Starting your App

## Heroku Settings

### Deleting Your App