+++
title = 'It Was Supposed to Be a Joke'
date = '2026-12-16T09:32:07+01:00'
draft = true
tags = ['development', 'ramble']
summary = 'I joked that we could add annotation tools to our viewer with a browser extension. We ended up using it in a clinical trial.'
image = { src = 'image.jpg', thumb = 'thumb.jpg', alt = 'A pigeon faces a touchscreen showing a breast tissue image between blue and yellow buttons.' }
+++

## What the doctors needed

- Same company, same viewer as [The one-FPS microscope](/blog/2026/10/the-one-fps-microscope/).
- We were working on a suite that used machine learning to detect possible cancer-related mutations. Another team worked on training the algorithm; we built the tools the doctors would use.
- Doctors needed a quick way to mark potential mutations in the viewer. The study would compare the algorithm's accuracy with the doctors'.
- The trial was supposed to start soon. Building the feature into the viewer meant development, verification and validation, and then rolling it out to doctors.

![A pigeon faces a touchscreen showing a breast tissue image between blue and yellow buttons.](image.jpg)

*Not the algorithm we were using, but hey, this looks cool too.*

*[The pigeons’ training environment](https://doi.org/10.1371/journal.pone.0141357.g001), Figure 1 from Levenson et al. (2015), PLOS ONE, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Resized for the post; resized and cropped for the thumbnail.*

## It was supposed to be a joke

- I was trying a few silly things with the viewer's Three.js library and realized a browser extension could add the annotation tools.
- I joked about it to an architect or a manager, maybe both. Even after I said I was joking, they took it seriously enough to ask me to build it and see if it could work.
- It took less than a day. If I remember anything about that conversation, this is where it goes: what did I expect them to say, and when did I realize they meant it?

## Then mostly silence

- I think I had to do some risk analysis. The gist, as I remember it, was basically “yeah, no risk.” I don't remember the exact wording.
- We added the extension to our TFS pipelines so they could ship the ZIP. For months, nobody really talked about it, apart from the occasional question from my team. It got a few laughs, but it felt a bit awkward. Apparently, they'd been using it to annotate a bunch of data for the trial.

## Why it still felt strange

- I think the study got the result we wanted: roughly similar accuracy. Keep that tentative unless I can verify what the study actually found.
- The decision to try it happened fast, and using a browser extension still felt like a hack. End on what it felt like to build something in less than a day to see if it would work and then find out it had become a trial tool.
