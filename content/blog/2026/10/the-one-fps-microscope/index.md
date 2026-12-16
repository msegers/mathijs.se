+++
title = 'The one-FPS microscope and our performance test suite'
date = '2026-10-23'
draft = false
tags = ['performance', 'debugging']
summary = 'Legacy, AngularJS, IE9, and an enterprise interpretation of performance testing.'
+++

This is more of a story. I don't want to blame or poke fun at a company,
but it's a typical example of a company following so many rules that it loses track of what matters (at times).

At some point in time, I was working on rewriting a viewer app from a deprecated Microsoft technology in JavaScript, AngularJS specifically.
This company was a large medical enterprise. For those who've worked there, this might sound familiar: risk analysis, long planning sessions with too many people, and enormous checklists to verify before release.
This was long before AI, and we were quite modern with some of our testing. There was a team writing tests using Gherkin and some browser manipulation framework. I forget which one, even though I wrote tests in it back then. But I digress.

Once or twice during my time at the company, we went through a release phase. That meant engineers had to go through a long list of manual tests. Typically, everyone had to chip in to make it possible.
Most of my team and I stayed out of the testing process for as long as possible. Our team was one of the largest contributors to the product in terms of feature development (velocity), and my manager wanted the other teams to do the bulk of the test work.
We escaped the first testing round, but during the second release we had to participate after a couple of weeks. I can say our team was not looking forward to it.

After a week or so, I'd gone through a few dozen checklists and fixed bugs where they appeared. Then I finally stumbled upon something interesting: there was a performance test!
I was a bit curious, as I knew the application performed terribly in certain conditions. Doctors typically used IE due to IT restrictions in hospitals,
but we tested mostly on Chromium-based browsers, which were blazingly fast at rendering WebGL compared to IE.

Well, there were only a few test cases. I opened the first one:

```
Click Start → Control Panel.
Click System and Security → System.
Locate CPU Model
GHz should be above the specified minimum
Locate RAM
GiB should be above the specified minimum
```

I believe I was surprised at first. Then I quickly started laughing with my co-workers about how to pass this test. Of course, my developer laptop exceeded these settings.
But there was not a single test to "drag the viewer" or "draw an annotation" or similar (well there were some but not for recording performance).
I thought it was pretty funny that we covered all these features, but measuring frames per second while dragging would have told us whether the product was usable.

My memory of exactly how we proceeded from here is a bit blurry, but we did escalate this to my manager and the principal architect.
We did run some test scenarios at first, throttling the CPU and using stock IE9.
It was clear right away that performance was practically unusable in IE, about 1 frame per second...

I do remember that one of the most talented developers and I spent a couple of weeks testing, improving performance and drafting some test cases.
This was the first time I really got into using Chrome DevTools to see what calls were made and what could be optimized or cached. Think micro-optimizations like avoiding inline `() => {}` functions, as functions being called hundreds of times per second would have a big impact on garbage collection.

We got IE9 to render at slightly above 10 FPS, and we had more to back up our recommendation to use Chrome in hospitals. We drafted tests to run in IE9 or whatever browser was standard, since we'd all been testing in browsers our customers weren't using. I learned a bunch about how useful Chrome DevTools could be for performance work, and I ended up having a bunch of fun in the weeks I'd been dreading.
