+++
title = 'It Was Supposed to Be a Joke'
date = '2026-12-16T09:32:07+01:00'
draft = false
tags = ['development', 'ramble']
summary = 'I joked that we could add annotation tools to our viewer with a browser extension. It ended up helping train the algorithm we used in a clinical trial.'
image = { src = 'image.jpg', thumb = 'thumb.jpg', alt = 'A pigeon faces a touchscreen showing a breast tissue image between blue and yellow buttons.' }
+++

Just a bit less than a decade ago, I was working at a med tech company, the same one I mentioned in [The one-FPS microscope](/blog/2026/10/the-one-fps-microscope/).
At the time, we were working on a suite for detecting malignant tissue in digitally scanned breast tissue slides. It was a serious topic, but sometimes things around the business were a bit strange.
I mean, the picture in this post is from an entirely different study: pigeons can be trained to tell images of benign and malignant breast tissue apart. Very cool and on topic.
Basically, my team was building the UI and the tools the pathologists would use, while another team developed the machine learning algorithm that would do the detection automatically.

As we got closer to our MVP, we needed to get a clinical trial done. Basically, whoever got there first could set the standard for tools that make suggestions to pathologists and potentially keep the competition away.
There were a bunch of issues to tackle, including getting anonymized data (we built tooling for that too) and actually having the tools to run the trial.

![A pigeon faces a touchscreen showing a breast tissue image between blue and yellow buttons.](image.jpg)

*Not the algorithm we were using, but hey, this looks cool too.*

*[The pigeons’ training environment](https://doi.org/10.1371/journal.pone.0141357.g001), Figure 1 from Levenson et al. (2015), PLOS ONE, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Resized for the post; resized and cropped for the thumbnail.*

So the data was in place, but how would we mark it for training? We didn't have the right tooling hooked up to the system yet. And getting it built and merged meant going through the release cycle, which typically took months.

After this was brought up I tested a few things.
I checked if we could access our Three.js library from outside and realized external code could theoretically provide the missing tools.
I joked about it during a meeting with our manager or architect present, maybe both.
Even after I said I was joking, they took it seriously enough to ask me to build it and see if it could work.
So I thought, why not? I hacked together a browser extension in less than a day. It added a button to our toolbar and saved the data in our document storage. Without the extension installed, it looked like a regular annotation. With the extension installed, a tag identified it as a specific type of annotation. Done is done. I demoed it the next day. Since it was a separate tool, we did a minimal release cycle with its own risk analysis and its own pipeline in TFS.

And then... nothing. At least, we didn't hear about it for a while. When the trial came up at a town hall, we asked about it and learned that pathologists had used the tool to mark areas of interest on the slides. Those annotations helped train the algorithm that was used in the trial. We never really talked about it again or heard much more about it.

As I recall, the algorithm ended up with accuracy similar to the pathologists', which was the goal.
The whole thing did feel weird. I joked about a potential solution, and within a week we'd released it as an internal tool. Then radio silence, and it turned out that little extension had helped get the algorithm ready for a clinical trial.
