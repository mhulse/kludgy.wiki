As of April, 2019, there’s one big limitation with OS X’s API for setting desktop backgrounds … Basically, you have to have run this script while focused on a desktop space.

- [The `NSWorkspace.shared.desktopImageURL` method should support setting wallpaper for a specific desktop space](https://openradar.appspot.com/radar?id=4998027479613440)

Optimally, Apple’s API would allow us to set all desktops from a script, without having to be in one particular desktop space.

Currently, my best suggestion is to run this code on the desktop you want the image to appear. Alternatively, you could just generate images and use OS X’s System Preferences random desktop image: [[Desktop pictures]]

