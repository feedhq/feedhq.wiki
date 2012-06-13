If you've arrived here, it's probably because you're seeing the FeedHQ User-Agent in you logs.

## What is FeedHQ?

FeedHQ is an open-source (BSD-licensed) web-based feed reader. It is built with readability and mobility in mind.

## What kind of traffic does FeedHQ generate?

FeedHQ does a couple of things:

* It polls your Atom or RSS feeds for updates
* In some cases, it makes `HEAD` requests to your articles
* It tries to fetch your site's favicon

You should see two kinds of `User-Agent`s in your logs. The feed fetcher itself:

`FeedHQ/0.X.Y +https://github.org/feedhq/feedhq (1 subscriber) - https://github.com/feedhq/feedhq/wiki/User-Agent`

The favicon fetcher (you shouldn't see it often):

`FeedHQ/0.X.Y +https://github.com/feedhq/feedhq (favicon fetcher) - https://github.com/feedhq/feedhq/wiki/User-Agent`

The feed checker (not often either). If your site failed more than 20 times, FeedHQ mutes it. The feed checker takes care of unmuting it in case it comes back online.

`FeedHQ/0.X.Y +https://github.com/feedhq/feedhq (feed checker) - https://github.com/feedhq/feedhq/wiki/User-Agent`

And you might see this one, the link checker:

`FeedHQ/0.X.Y +https://github.org/feedhq/feedhq (link checker) - https://github.com/feedhq/feedhq/wiki/User-Agent`

Note that the link checker only makes `HEAD` requests to check that your links actually work. **It does not steal your content**. **You really don't want to ban the link checker** as it may cause harm to some of your subscribers.

While you're here, we recommend that you implement [PubSubHubbub](http://code.google.com/p/pubsubhubbub/) for your feeds if it's not already the case. It'll propagate your updates faster to your readers. There are [many plugins](http://code.google.com/p/pubsubhubbub/wiki/PublisherClients) for different content publication systems.

Thanks for reading this!