+++
title = 'It Was Supposed to Be a Joke'
date = '2026-12-16T09:32:07+01:00'
draft = true
tags = ['development', 'ramble']
summary = 'I joked that we could add annotation tools to our viewer with a browser extension. We ended up using it in a clinical trial.'
image = { src = 'image.jpg', thumb = 'thumb.jpg', alt = 'Close-up of a rock pigeon in profile.' }
+++

## What the doctors needed

- Same company, same viewer as [The one-FPS microscope](/blog/2026/10/the-one-fps-microscope/).
- We were working on a suite that used machine learning to detect possible cancer-related mutations. Another team worked on training the algorithm; we built the tools the doctors would use.
- Doctors needed a quick way to mark potential mutations in the viewer. The study would compare the algorithm's accuracy with the doctors'.
- The trial was supposed to start soon. Building the feature into the viewer meant development, verification and validation, and then rolling it out to doctors.

![Close-up of a rock pigeon in profile.](image.jpg)

*Not the algorithm we were using, but hey, this looks cool too.*

*[Pigeon portrait 4861](https://commons.wikimedia.org/wiki/File:Pigeon_portrait_4861.jpg) by [Dori](https://commons.wikimedia.org/wiki/User:Dori), via Wikimedia Commons, under [CC BY-SA 3.0 US](https://creativecommons.org/licenses/by-sa/3.0/us/). Resized for the post; resized and cropped for the thumbnail. Both versions use the same license.*

## It was supposed to be a joke

- I was trying a few silly things with the viewer's Three.js library and realized a browser extension could add the annotation tools.
- I joked about it to an architect or a manager, maybe both. Even after I said I was joking, they took it seriously enough to ask me to build it and see if it could work.
- It took less than a day. If I remember anything about that conversation, this is where it goes: what did I expect them to say, and when did I realize they meant it?

## Then mostly silence

- We added the extension to our TFS pipelines so they could ship the ZIP. Then mostly silence. Apparently, they just used it in the trial, which I found a bit funny.
- What do I actually remember about finding out it was in use? Keep that separate from what I don't know about the rollout.

## Why it still felt strange

- I think the study got the result we wanted: roughly similar accuracy. Keep that tentative unless I can verify what the study actually found.
- The decision to try it happened fast, and using a browser extension still felt like a hack. End on what it felt like to build something in less than a day to see if it would work and then find out it had become a trial tool.
