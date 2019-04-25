## Kludgy v1

A few years back, I created this first version of Kludgy:

- [Kludgy v1.0.0](https://github.com/mhulse/kludgy/releases/tag/v1.0.0)

It used a combination of shell scripting and a hodgepodge of other people’s Node.js modules.

Due to this mixture code, I named the repo “Kludgy”:

> A kludge or kluge is a workaround or quick-and-dirty solution that is clumsy, inelegant, inefficient, difficult to extend and hard to maintain. This term is used in diverse fields such as computer science, aerospace engineering, Internet slang, evolutionary neuroscience, and government.

Kludgy v1 worked for a while, but after several months it broke. I later discovered [a bug related to the copyright string being hard-coded](https://github.com/mhulse/kludgy/blob/fa39840b0566a9b25b39e9fd8141657ccabb4cd8/kludgy.js#L50) and after applying a fix, I realized that critical 3rd party dependencies stopped working …

## Kludgy v2

Due to the annoyances of having to depend on other people to keep their code maintained, I decided to take matters into my own hands and wrote these modules:

1. [rand-land-coords](https://github.com/mhulse/rand-land-coords)
1. [rand-street-view](https://github.com/mhulse/rand-street-view)
1. [tile-parser](https://github.com/mhulse/tile-parser)
1. [tile-urls](https://github.com/mhulse/tile-urls)
1. [tile-url](https://github.com/mhulse/tile-url)
1. [parallel-image-downloader](https://github.com/mhulse/parallel-image-downloader)
1. [equirectangular](https://github.com/mhulse/equirectangular)
1. [fisheye](https://github.com/mhulse/fisheye)
1. [simple-gps](https://github.com/mhulse/simple-gps)
1. [internet-shortcut](https://github.com/mhulse/internet-shortcut)

My primary goal in writing a new version of Kludgy was to use as few 3rd party dependencies as possible. The above list is the end result of this endeavor.

More information coming soon!