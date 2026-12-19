---
layout: post
title: "SaaSpocalypse? Precisely what we need!"
date: 2026-12-16
author: Eric Harris-Braun
author_image: /blog/assets/images/authors/eric.jpg
card_image: /blog/assets/images/posts/saaspocalypse/hero.png
image: https://moss.social/blog/assets/images/posts/saaspocalypse/og.jpg
canonical_url: https://blog.holochain.org/saaspocalypse-precisely-what-we-need/
tags: [saas, holochain, notebooks, moss]
excerpt: "An apocalypse is, literally, an uncovering -- a revelation of what is, and what could be. What does the SaaSpocalypse tell us about the power we give away and could take back?"
---

*This post was first published on the [Holochain blog](https://blog.holochain.org/saaspocalypse-precisely-what-we-need/).*

This year we have seen multiple crises triggered by LLM advances in software development — ranging from crises as they relate to the IP used to train them, to wayward agents paying unauthorized visits to, say, the Australian health care system, to CEOs casually suggesting there’s a one in ten chance AI destroys civilization. We also saw real financial crises: in particular, the so-called “SaaSpocalypse” at the beginning of 2026, which wiped about $285 billion of market value from software companies in a single day, and close to $1 trillion within a week. This drop happened for two primary reasons:

1. First, investors reasoned that if agents can do the work of many people, then companies need fewer seats, and for SaaS companies that price per seat, fewer seats means less revenue.
2. Second, and more existentially damning: why even pay for a web-based SaaS tool if you can simply vibe-code it, using an agent to build whatever enterprise software you need in a few days?

Now, at the index level, software stocks have recovered, but the financial pendulum obscures what actually happened. The recovery came from security and infrastructure companies — whereas the application SaaS companies (e.g. Salesforce, ServiceNow, Adobe, HubSpot, monday.com), are still down 30-50% for the year, even as they reported revenue growth of 11-20%. What that means is that the market isn't saying these businesses are having difficulty competing — it’s saying it no longer believes in the viability of the model.

Arguably more interesting, even as the markets were destroying billions in value (the term SaaSpocalypse itself was coined by an analyst at Jefferies), technologists themselves were much more even-handed in evaluating the event.

For Wall Street’s traders, an apocalypse has a straightforward meaning: it is an “end-of-the-world” event. But that meaning is recent, dating only from around 1940. The word comes from the Greek *apokalypsis*, “an uncovering.” Some technologist readers may be familiar with Larry Wall's use of the term in this original sense when he wrote the [design documents](https://www.nntp.perl.org/group/perl.perl6.announce/2001/04/msg287.html) for Perl 6 back in 2001: 

> People get scared when they hear the word Apocalypse, but here I mean it in the good sense: a Revealing. An Apocalypse is supposed to reveal good news to good people. (And if it also happens to reveal bad news to bad people, so be it. Just don't be bad.)

The good news version of most apocalypses is an inverse of the bad news. I want to offer a good news interpretation for the SaaSpocalypse, which goes much deeper than a question of per-seat pricing, or agents doing the work of engineers, or entire companies. Here it is:

**Software as a Service, i.e. renting access to code that runs on servers, is a form of intermediation that for many, many use-cases is no longer necessary.**

Now, AI agents are part of this picture, but only part. An agent can rebuild a web app for you in a few days, but then you are just hosting it yourself, and now *you* are the intermediary. The deeper shift is that we can now transcend the fundamental intermediation introduced by the architecture of the web.

What does this actually mean? 

I can hear people say: “The web is all about disintermediation! It brings the power back to the people!” Well, this is architecturally true only in regards to *publishing*. Ironically, publishing isn't what Tim Berners-Lee set out to build. His [1989 proposal](https://www.w3.org/History/1989/proposal.html) was about people at CERN collaboratively managing shared information, and his first browser was also an editor. But the client/server architecture that shipped made the “world-wide-web” a way for anybody to become a publisher. And because you can publish access to software, and then collect data from that process on your server, you can then become an intermediary to whatever patterns of human engagement your software provides, because YOU hold the data, and YOU also hold the code that processes that data. Even finding things was left to servers, which is how search engines became the biggest intermediaries of all. One interpretation of where we are right now: SaaS is the end-game of that architecture being developed out into a new form of intermediation.

From where I sit, the Apocalypse (which is to say, the “good-news” revelation) is that this intermediation is no longer needed, not just because I can have an agent code my web-app, but more fundamentally, because of the arrival of new distributed protocols and patterns: [Holochain](https://holochain.org/), which [Moss](https://moss.social/) is built on, and the work of our fellow p2p builders, like [Spritely](https://spritely.institute/), [p2panda](https://p2panda.org/), [Hypercore](https://docs.pears.com/), [Iroh](https://iroh.computer/), and local-first projects like [Automerge](https://automerge.org/).

In these patterns, architecturally, the software processes and the data are no longer held behind a server, as is inherent in the architecture of the Web. Instead they are held in-common together by the people participating in the “engagement space” that is that data and software.

I've understood this theoretically for many years now, but just last week this landed for me in the most practical possible way: our own bottom line. We've been looking at how to cut costs (as many people are) and we were reviewing our SaaS tool monthly burn, which runs at many thousands of dollars — and we are a small shop. In looking at which one to cut, I realized that after the [most recent updates](/blog/2026/10/28/mvp-vs-maturity/), Moss’ writing tool, [Notebooks](https://github.com/lightningrodlabs/notebooks), does most everything we need from HackMD and is actually better because the local search is faster, and you can work off-line, and the commenting is also better. So, I went to download all the notes we've ever created, which was about 1000, and realized that the importer didn't quite work and needed some fixes, and that one thing we did use in HackMD that hadn't been implemented was tags. An LLM made short work of this. This is the part that is true about agent development: the agent made the replacement cheap to build. But it's Moss & Holochain that make it “free” to run, with no server and no one in the middle.

So now we have a fully working replacement for HackMD, but crucially, Moss apps aren't web apps; **there isn't even any “local web server” to be deployed. Team members just activate Notebooks. That's it.** This is the real Apocalypse for SaaS: with distributed tech you regain control of your tools without needing any on-premises hosting expertise.

And furthermore, because the container isn't a web browser, it's Moss, integration is automatic. Any note that I have I can drop into any other Moss app via the “pocket”, and it becomes editable in-place.

<figure class="post-figure">
  <a class="zoom" href="/blog/assets/images/posts/saaspocalypse/note-in-chat.png" target="_blank" title="Open full size"><img src="/blog/assets/images/posts/saaspocalypse/note-in-chat.png" alt="A Notebooks note embedded in a chat message in Moss, open for editing in place"></a>
  <figcaption>A note embedded in a chat message, editable right in context. Click to enlarge.</figcaption>
</figure>

Of course, a fair question is what we gave up. HackMD ran the servers, did the backups, and kept our notes available. In Moss, every team member's device holds the notes, and changes sync directly between peers. This has some consequences: a group of just a few collaborators who rarely overlap when their devices are online may experience missing updates. To solve this you need at least one "always-on" node. But this is really easy to provide (see [wdocker](https://github.com/lightningrodlabs/moss/tree/main/wdocker) for an example), and will only become easier. As for backups, for a group like ours they simply aren't an issue: everybody holds all the data, and a thousand notes is not much data. For hApps where data volume is large enough that not everyone can hold all of it, backup is a real issue that needs addressing.

Then there are updates. SaaS vendors push updates on everyone at once, and they use that power to [enshittify](https://pluralistic.net/2023/01/21/potemkin-ai/): features move behind higher tiers, prices go up, and the tool you relied on changes under you. In Moss, updates are in the users' hands: your group decides when, or whether, to update a tool. And if you'd rather not think about it, auto-updating is easy too. What we do take on is responsibility for creating and maintaining the tool itself, which, as its builders, we were already familiar with.

And it's not just collaborative editing.  We now use Presence, our video conferencing app, for many of our calls. Not all of them: Presence doesn't have a mobile version (yet… we’ve got a functioning internal release though), so we still use Zoom sometimes, but we've cut back the number of rooms we pay for.

Stepping back, here’s the good news, the true apocalypse. If SaaS is costly, fragile, inflexible, and prone to capture, then the inverse must be fair, robust, accommodating, and immune to capture.

**My team can start meeting its needs right now:**

- without a per-seat cost
- without handing our data to a platform whose business model rewards intermediating it and harvesting it for its own benefit
- without the tool being enshittified out from under us (and because Moss and its tools are open source, we can always fork)
- without a systemic single point of failure: no provider whose outage takes everyone down at once, and if we want, we can run our own bootstrap and relay servers too
- without being part of anyone's centralized honeypot of customer data
- without ever having to export and migrate our data again: it's already on our machines
- without the risk of the vendor shutting down, being acquired, or sunsetting the product: the tool keeps running on our devices
- with offline work and fast local operations
- with integration across tools out of the box, no APIs or third-party glue required
- with full control over the tools we use, and the freedom to extend them, as the tags fix showed

None of these benefits are hypothetical. They come from real software we use every day, and they exist entirely outside the structural problem the SaaSpocalypse exposed. On a single Monday this month, Instagram, Facebook and WhatsApp went down, and an [Azure cloud storage outage](https://www.medianama.com/2026/12/223-azure-outage-indigo-meta-kotak-hdfc-disruptions/) forced IndiGo to cancel more than 230 flights and delay about 870 more.

Centralized systems, and the intermediaries who gate-keep them, carry an architectural vulnerability that no amount of cryptography or gate-keeping can fully remove. Any concentration of value, whether money or data, is a target. You can keep building thicker doors for the vault, but you’re just keeping one step ahead of the adversary. The real protection is not having a vault in the first place.

What we’re building with Moss on Holochain is a way of making it easy for you to do that. [Download a Moss 0.16 prerelease](https://github.com/lightningrodlabs/moss/releases) and give it a test drive. And keep listening closely, because as we see the needs revealed by the SaaSpocalypse, we’re rising to meet the most immediate ones with new Moss-based tools.
