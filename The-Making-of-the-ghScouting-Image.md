Hello, today I present to you my ramblings on creating the Raspberry Pi image to run ghScouting. Normally I would do this more formally, but I've made this image like 3 times now and I don't want anyone else to go through this pain again. I will lay out the entire remaking of the image as I go so it is clear how to replicate it in the future.

The reason I am remaking it yet again is because I accidentally created a [FrakenDebian](https://wiki.debian.org/DontBreakDebian#Don.27t_make_a_FrankenDebian) somehow, so I want to avoid someone trying to upgrade the Pi in the future and being greeting with a million unmet dependencies.

First of all, grab the latest Raspberry Pi image and burn it to an SD card. Make sure to enable SSH by `touch ssh`ing in the boot partition. Through this guide I'm going to assume you're on the school network, which as of right now (July 2021) blocks SSH and for some reason downloading any archives using `apt`. You really have two options here:

1. Set up a wireless hotspot and connect Pi and laptop. This is unbearably slow.

---
TO BE CONTINUED