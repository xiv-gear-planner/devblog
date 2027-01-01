---
title: 'Making it Fast, Part 1: Optimizing Xivgear Load Times'
description: 'How Xivgear loads fast despite the amount of data involved.'
pubDate: 'Dec 29 2026'
---

When you load a gear sheet, a lot of data is required to render it. This includes:

* Gear Items
* Materia
* Food
* Potions
* BaseParams - each in-game stat and how they apply to each gear slot
* Jobs - mainly for the per-stat cap modifiers
* ItemLevels - the effect of ilvl on stat caps
* The data for the set/sheet, if not local

This is on top of the resources needed to run and render the interface - CSS, JS, and Images. The site is almost
entirely client-side. In fact, early versions were served entirely statically. The client was entirely responsible for
loading resources and data.

Since you don't want to have to load more data when doing things like changing item filters, all of this data loads
up-front. That would normally be a painfully slow process, because you would have to do something like this in order to
open a shared sheet:

1. Wait for the HTML to load
2. Wait for the JS to load
    * Since the JS is chunked, you have to load one JS file in order to "discover" the other files, making this take
      even longer
3. Load the sheet data
4. Figure out what data is needed based on things like the job of the sheet
5. Load that data
6. Finally, display the results

This is slow, because it is an inherently serial process. This doesn't work if you want fast loading times, unless each
individual call is lightning-fast.

# Optimization #1: Static Preloads

In order to allow all of the JS to load quickly, Xivgear uses preload tags in the HTML to load the data in parallel,
even before the JS tries to fetch it. Adding `<link rel="preload">` accomplishes this. However, this only works for
static data and resources - what about things like Items, where it depends on the selected class/job? That's where the
second optimization comes in.

# Optimization #2: Server-Side Assistance

Rather than full-on Server-Side Rendering, a more lightweight server-side component uses some isomorphic code to do a
partial loading of the sheet that you requested.

What this allows for is that the server can load the data for the sheet, and then add more preload tags based on that
data. For example, it lets us add a preload tag for items, based on which job the sheet is for. Even though this adds a
small amount of latency from the server
needing to do some work and wait for requests, it saves a lot more time than the alternative. Doubly so, because it's
co-located with the underlying APIs that it needs to query in order to load the sheet. This is also where the
OpenGraph tags come from (for social media previews), so it could be argued that this latency hit is necessary anyway.

In other words, referencing the un-optimized process, this means that the client can do #2, #3, and #4 in parallel,
rather than sequentially.

# Optimization #3: Larger Data Chunks

If you have an API that you don't intend to cache, you should try to make calls as small and lightweight as possible.
If, on the other hand, you employ heavy caching, that's not necessarily true. Instead, you want calls to be as re-usable
as possible. Every call in the entire loading process can be cached, so larger calls are generally preferable.

Xivgear sits behind Cloudflare, so the caching is effectively free. This means that we lean towards heavy calls.
For example, Food, Materia, and Potions are all loaded as a single chunk, regardless of any details of the sheet.
Items are instead segmented by job, with multi-job sheets loading multiple jobs worth of items in a single call.
This results in a fairly large response, but it still ends up in typically better performance. The fact that it gets
preloaded further reduces the negative impact of the larger response body.

One exception is that when certain server components like the stats API load sheets, they actually load individual items
by their IDs. This is because it does so via an internal HTTP call, with no Cloudflare involved. This also reduces heap
allocations for both the stats API and the data API, since it can send the minimal amount of data needed to service the
request.

# Applying This to your Own Project

The first thing you need to do is look in your browser dev tools, specifically the waterfall graph of load times. From
there, figure out what is waiting for what, and see if there's a way to preload it. For example, if you have an API call
that would normally be performed by `fetch`, that would require the JS to load first. Try to preload it instead, so that
it can load in parallel. Also see if there are data calls that depend on other data calls, and see if there's a way to
either combine them or preload them in parallel. Use server-side rendering intelligently to assist with loading times,
rather than to slow them down by making the server do too much work that the client is going to do anyway. And of
course, use something like Cloudflare and design around cacheability.

Don't go overboard with preloading - make sure that the thing you're preloading is actually contributing to a
bottleneck. If you have something that takes a long time to load, you should try to start its loading as early as
possible. Making other things preload in parallel when they're going to have to wait for that single heavy call can be
counterproductive.

That's it for part 1. In part 2, I'll talk about some of the purely client-side performance optimizations.

