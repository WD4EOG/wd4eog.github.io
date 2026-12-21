---
classes: wide
title: "Old but gold: The Kenwood TS-440"
date: 2026-12-21T12:39:00
categories:
  - blog
tags:
  - new
  - Kenwood
  - HF
  - CARC
  - KF4YPD
---
A return to the hobby after a 14-year hiatus. 
by KF4YPD - CUARC President Emeritus, 2010-2011

Thanks to some healthy peer pressure from one **K4BAN**, and a desire to put more junk in my basement, I picked up a TS-440S at the Stone Mountain Hamfest this year. Wow, what a beautiful rig. All grayish and heavy, with a delightful matching PS-430 “linyer” power supply. I'm also told this rig has “the legendary” Kenwood audio. Such a great radio, even Kenwood themselves still host a [PDF of the owner’s manual.](https://www.kenwood.com/usa/Support/pdf/TS-440.pdf)

Got this bad boy home, threw up an Amazon-[special EFHW](https://www.amazon.com/gp/aw/d/B0DR8TNYP3) 40-10m wire antenna in the trees. Currently in an inverted L due to available supports, maybe 20 feet up. A slingshot is on my Christmas list to get a little more elevation at some point. Could I have built an antenna instead? Yes, but we’ve learned impatience at the hest of two-day delivery.

First contact made it out to Missouri, and I've since had success up and down the East Coast and a bit into the Midwest, as expected given the antenna orientation. Primarily working 20m in current conditions, with my best signal reports coming back from the NY/PA/NJ area. Seems like about 800 miles is the sweet spot on 20m with the current antenna configuration.

After logging a handful of SSB contacts, I was eager to get rolling on some “modern” digital modes that either didn't exist or weren't particularly popular when I was last on the air circa 2012. Namely, FT8.

Now, the TS-440S does have CAT control capability, and two big ole connectors on the back to support it. There's a catch, though: you have to install a couple of ICs to actually bring the serial connection out to those ports. Luckily, the 440 was popular enough that folks are still keeping these ICs in stock. I picked mine up from [Jahnke Electronics](https://jahnkeelectronics.com/product/ic10-chipset/), a familiar name in vintage radio circles, particularly for their Kenwood repairs.

The ICs arrive, and mind you, I haven't touched a discrete IC like this since electronics lab. Man, what a throwback to be fitting chips into slots. Everything is big, solid, and easy to handle. None of that finagling components on a modern PCB nonsense.

<figure style="width: 80%" class="align-center">
  <img src="../../assets/images/posts/ts440-3.png" alt="">
  <figcaption class="figure-caption text-center"> Top view of the internals. We’ll have to get in behind that shiny shield in the front to install our ICs. Also note the ATU on the right side. It’s dead and I’m not sure why, but I’ll throw a sacrificial ATU-100 inline instead, the collective wisdom is that unless there’s an obvious open inductor, or something scorched, not to bother mucking with the ATU.</figcaption>
</figure>

At first, I don't quite get the big IC seated properly, and the radio boots into either the “dots of doom” or all 8s. Both equally frightening, but an easy enough fix. 47 screws later, the case is back together and we're off to the races. I'm a little shocked to have to select a 4800 baud rate, but I guess things were slower back in the '80s when this rig was made.

<figure style="width: 80%" class="align-center">
  <img src="../../assets/images/posts/ts440-ics.png" alt="">
  <figcaption class="figure-caption text-center"> Here’s the two IC’s installed for CAT control - this is on the backside of the front panel assembly, usually hidden behind a shield</figcaption>
</figure>

Remember, I'm some 14 years out of the hobby, so I'm also navigating the wild world of ham radio software that's no longer familiar to me. I recall last using HamRadioDeluxe and DM for CAT and digital modes, back when RTTY was on the way out and PSK31 was the cat's pajamas.

I run into trouble with CAT control directly from WSJT-X, and from [World Radio League](https://worldradioleague.com/), fiddling with all the associated settings to no avail. Luckily for me, [HRD](https://www.hamradiodeluxe.com/) hasn't changed a lick in 14 years and still works smooth as butter for CAT control on the 440. So I run that in the background, and WSJT-X pretends HRD is the radio. A bit janky (Jahnke?!), but it works. Something to figure out before my 30 trial of HRD ends.

This radio even has dedicated AFSK IN and OUT audio ports on the back for connecting to the computer. They use RCA connectors, like your old-timey phonograph. Based on some rock-solid Googling, a standard camcorder RCA-to-3.5mm TRRS connector appears to have the correct pinout to plug directly into the laptop's headset jack.

For now, though, I'm using whatever I had in the cable bin. This means I'm stuck using the headphone port instead of AFSK OUT, along with an el-cheapo USB sound interface that I think is leftover from a Raspberry Pi birdcall ID setup.

So far made some 63 FT8 contacts over one weekend to 11 DX entities and 21 states. The furthest contact was some 4900 miles to Italy.

One other minor flub that came up after operating digital for a bit, the power supply fan (that doesn’t turn on till it reaches 50C, I think), has a clicky sounding bearing, so took that right out and ziptied a 120mm case fan to the top, and plan to replace the original fan in the back with an 80mm PC case fan, which will require a little [3D printed adapter plate](https://www.thingiverse.com/thing:4315961) to mate with the old mounting holes, but luckily someone already came up with that. Also, since the 440 knob doesn’t have a finger hole [printed](https://www.thingiverse.com/thing:7369846) a new knob for that as well

Overall, I’m pretty hyped about, as my wife refers to it, collecting my pokemon (QSOs/DXs/states/grids/whatever) and have found FT8 to be a very satisfying doomscroll-esque version of chasing down contacts.


<figure style="width: 80%" class="align-center">
  <img src="../../assets/images/posts/ts440-1.png" alt="">
  <figcaption class="figure-caption text-center"> Summary of contacts made using SSB and FT8 on my TS440</figcaption>
</figure>

## Future Work:

1. Clean up audio interface for digital
	- Get the correct cables to use both AFSK ports and ditch the headphone jack
	- Compare background/conversion noise levels on USB interface vs built-in
		- Ferrites on everything
2. Install external antenna tuner
3. Install optional SSB and CW filters because unpopulated slots bother me
4. Get antenna up higher
5. Sort out permanent coax routing that doesn’t have to move to mow the lawn
6. Add string lights to the backyard
	- “For the vibes” but also for the messenger wire that could be either loaded up as a radiator or used as counterpoise.
	- May also be used to route coax overhead so I don’t have to move it to mow the lawn
7. Figure out CAT control without HRD
8. New shack computer
	- Interim: Hannah’s spare laptop
	- Future: old mac mini that needs a purpose
	- Future future: Raspberry pi, once WRL releases a Pi build (they say its in the works)