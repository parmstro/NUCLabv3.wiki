## Hello Builder - Have Fun!

This is where I provide a general overview and parts list for the build.

I started collecting Intel NUCs a long, long time ago when the first came out. I blame [Matt Smith](https://github.com/rhmjs). Matt is the [Cyrano Jones](https://en.wikipedia.org/wiki/The_Trouble_with_Tribbles) of my NCC-1701. I have had to come up with ever more novel designs to support the exploding population of these devices. This repo and wiki is dedicated to the latest revision. Part Number NUC-1701-C. :-)

There are several aspects to the design. The case, the power distribution board and the parts list. The case drawings are in a final state, as are the power distribution board drawings. The parts list is... a work in progress. I hope to pull it all together soon.

## Tools and Suppliers

I used [QCAD](https://qcad.org/en/) Pro to develop the case drawings. QCAD is a great open source project. The drawings are in DWG format and should be manageable by any quality CAD program and consumable by CNC router or mill software. The cases pictured in this site were manufactured at [Central Industrial Solutions](https://centralindustrial.ca/) in Cambridge, Ontario, Canada. Excellent shop and service for end to end custom manufacturing. Thanks Matt Murphy!

I used [Fritzing](https://fritzing.org/) (another OSS project) to develop the simple power distribution board. I had the boards manufactured by [Aisler](https://aisler.net/products/boards). They do make beautiful boards. Submit your drawing, they ship your boards fast. The boards were very well prepared. Soldering was a dream and the finish exceptional.

I used [Digi-Key](https://www.digikey.ca/) for most of the electronic and cabling parts. I provide manufacturer and Digi-Key part numbers in the BoM. I don't know if you have Digi-Key accessible in your region, but I have ordered items at 9PM EST and received them by noon the following day. **Fast!**

## The Chassis Basics

The chassis is designed to be a self-contained lab. It is designed to support 14 Intel NUC motherboards, 1 16-port 1Gb unmanaged network switch and 14 off-board ssd drives. My current build uses old hardware - Intel NUC5i5MYBE motherboards. Getting these parts these days would be hard, but any standard NUC board will fit. A colleague is building out with NUC8v5PNB boards - same hole pattern.

I have done hot-rodding of these systems in the past, you can use a sata board developers extension to connect higher performance network cards or additional cards to the systems. There are slots on the back of the chassis if you want to go crazy and mound something for an external storage network or go 10Gbe. That is getting a bit carried away though :-) (as if we haven't crossed *that* particular line long ago...) These sorts of items will be on the "Other bits" page.

If you are looking for what to do with the beast when you are done, check out the labbuilder2 project. This will spin up a bunch of RHEL bits. The automation should work for upstream projects too. Mileage will vary...

Have fun and enjoy your build whatever you do with it. 

If you want to add new drawings with hole patterns for alternate deployments, etc.. PRs are welcome.

Cheers, 

Paul