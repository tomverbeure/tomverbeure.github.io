---
layout: post
title:  Creating Tektronix TDS Knobs that Look Like the Real Thing
date:   2026-12-06 00:00:00 -1000
categories:
---

* TOC
{:toc}

# Introduction

When I repair old test equipment, not only do I want the unit to work again, but
I also want it to look as good as it possibly can. One of the most common issue
with units bought on eBay or at flea markets is missing knobs.

My TDS3014B was no exception: in addition to a smashed screen, all the rotary
knobs were gone.

Replacements can be bought from Tektronix for around $10 per knob or, if you're
lucky, on eBay. I once saw a full set of 7 knobs for $40 which is almost reasonable
but still too much.

The obvious alternative is to make them yourself with a 3D printer.

Of course, I'm not the first one to do this; there is 
[a long-running thread on EEVblog](https://www.eevblog.com/forum/testgear/replacement-knobs-feet-and-fittings-for-test-equipment/) 
dedicated to make them for all kinds of brands and units, and you can find 3D models 
on sites such as [Printables.com](https://www.printables.com). 

The problem is: they just don't look good enough. I want them to look just like the
real thing, or at least close enough to trick people into thinking that they're original.

The author of [these knobs](https://www.printables.com/model/666983-best-tektronix-knob-probably-ruedas-tektronix)
claims they're the *best Tektronix knobs (probably)* out there:

![Printables - Probably best knobs](/assets/tds3052/knobs/printables_best_knobs.jpg)

The incorrect color can be fixed with paint but the design just doesn't match the real one:

[This *Better Tektronix knob*](https://www.printables.com/model/914585-better-tektronix-knob) 
is indeed better:

![Printables - Small knob](/assets/tds3052/knobs/printables_small_knob.jpg)

I tried it, painted it, and it came close. But the knob indentations are round
instead of square and they don't flow over into the front of the knob. If you didn't know 
any better, you could be tricked, but... not good enough for me.

I wanted knobs that are so close to the original that the only thing that gives it away
is that they're only slightly off color, and maybe with a different feel to it. 

This is the result:

![Tektronix TDS knob: original vs new closeup](/assets/tds3052/knobs/knob_orig_vs_new_closeup.jpg)

In this close-up zoom under a bright light, you can see some minor imperfections, but 
under normal conditions and viewing distance, they look like the real thing:

![Tektronix TDS knob: original vs new](/assets/tds3052/knobs/knob_orig_vs_new.jpg)

In the picture above, I'm still mixing the original and new knobs, but that's just for
comparison. One of my TDS3000 scopes will get all original knobs, the other only
new knobs so that the difference is even less obvious.

While I created these knobs for my TDS3052 and TDS3014B, the 3D design works for many
Tektronix devices[^compatible], though the color and finish[^finish] that I use here may not be quite right. 
They are not compatible with TDS500, 600 and 700 series though.

[^finish]: The original knobs on my [TDS7104](/2026/08/23/Tektronix-TDS7104-Refurbishing.html) 
           had the same mechanical design, but they had thin, transparant, rubberized layer on 
           top of it, that's easier to get dirty and much harder to clean.

[^compatible]: Here's a non-exhaustive list of device families with knobs that have the same
               mechanical design: TDS200, TDS1000, TDS2000, TDS3000, TDS3000B, TDS3000C, 
               TDS5000, TDS5000B, TDS7000, CSA7000, TDS8000, CSA8000, TLA700, TLA7000.
               There are other devices, such as the DP2000 series, with the same D-shaft 
               on which the knobs will fit even if the mechanical design is a bit different.

# From FreeCAD to SolidCraft

*You can skip to the [next section](#le-big-knob-and-a-small-one-too) this if you don't 
care about what software they were designed with.*

Since I couldn't find any model that was good enough, a DIY design was the next option. 
I've spent probably a hundred hours on FreeCAD when designing my LED ball, many of those
in frustration, but even then I never got the hang of it and in the end I scripted most 
of the design with the horribly inconsistent FreeCAD Python API.

For my second LED cube, I used [Onshape](https://www.onshape.com/en/) instead. It was a 
revelation and made me realize that maybe I wasn't the problem after all. But Onshape is 
a commercial tool, and while it's free for non-commercial use, I'd still prefer something 
open source.

Enters the stage: [SolidCraft](https://solidcraft.io).

[![SolidCraft](/assets/tds3052/knobs/solidcraft.jpg)](/assets/tds3052/knobs/solidcraft.jpg)
*(Click to enlarge)*

SolidCraft is one of the many new AI-coded software tools[^mitcad]. These are of questionable 
quality, a pretty looking GUI with little substance, and no developer community behind
it. SolidCraft is different: in less than the 2 months (!) since it was started, it has
seen an astonishing 29,000 GitHub commits[^github_overload], a number that often goes up
by 1000 per day. It has a GUI that closely resembles Fusion360, uses a Rust translation of 
SMLib, a decades old commerical geometric modelling kernel that was recently made open source, 
and works for Windows, MacOS, Linux and, like Onshape, as 
[a web application](https://app.solidcraft.io). 
Despite its young age, it far exceeds the needs of a CAD noob like yours truly.

[^mitcad]: [Mitcad](https://mitcad.org) is another AI-coded open-source parametric 3D CAD 
           application that's going neck and neck against SolidCraft. Go to their respective websites
           and you could be mistaken into thinking that they're the same program.
           I don't think one is materially better than the other. Just give both of them
           a try.

[^github_overload]: If you were wondering why GitHub has seen so much downtime recently,
                    here's your answer. They're being pummeled into submission by an 
                    avalanche of AI coded commits.

SolidCraft has an MCP interface so that Codex, Claude or whatever can do the design for you,
but I prefer to have old school fun and did everything myself.

I used version v0.54.1, but there's a new release almost every day and so far files
from older versions can always be read by later versions.

*I wish there were something like SolidCraft that was coded without AI, but when even Linux and
FreeCAD have embraced AI contributions, I think that train has left the station.*

# Le Big Knob and a Small One Too

I used that better small knob design to get some dimensions and design ideas and went to work.
A lot of trial and error later, I ended up with this:

[![Teknob Big](/assets/tds3052/knobs/teknob_big.png)](/assets/tds3052/knobs/teknob_big.png)
*(Click to enlarge)*

The original TDS knobs have a center shaft that sticks 1 mm out of the bottom
plane. When mounted on the scope, the shaft prevents that the bottom surface of the knob 
rubs against the front panel.

One could achieve the same result by limiting the depth of the shaft hole in the
knob body so that the scope shaft doesn't go deeper, but I decided to stay true to
the original design:

![Teknob Big Center Shaft](/assets/tds3052/knobs/teknob_big_center_shaft.png)

A consequence is that the large knob consists of 2 parts to avoid having an unsupported bottom
surface or using supports for 3D printing.

One of the huge disadvantages of FreeCAD is the convoluted way to handle multiple
objects with the same sketch. It's *possible* to do it, but there are non-intuitive
roadblocks everywhere. No other CAD program that I've tried has this issue; neither
does SolidCraft. You can create a single sketch with all the features that will 
be needed for multiple operations and bodies, and it just works.

Here's the horizontal master sketch for the big knob:

![SolidCraft horizontal sketch](/assets/tds3052/knobs/horizontal_sketch.png)

Another issue that gave me nightmares in FreeCAD was the way to fix errors after
changing something many steps before. In SolidCraft, those fixes were trivial. 

*FreeCAD is seeing rapid development now too, so my gripes will hopefully be out of date.
But over the past 8 years, I tried so many times to get comfortable with it and 
there was always something in the way. I have given up.*

The design method of the small knob is similar to the big one, it's mostly the center
radius that's reduced:

[![Teknob Small](/assets/tds3052/knobs/teknob_small.png)](/assets/tds3052/knobs/teknob_small.png)

The small knob consists of only 1 part, with a transition from the narrower section to
a wider one, but since the wide section is only slightly larger than the center, it
works well enough.

I spent way too much time on getting the details of the knob indentations right. In
the picture below, the real Tektronix knob is on the right. In the left knob, the
indentation, marked in red, is too deep. That's fixed in the knob next to it, but
the transition from the side wall to the front (blue rectangle) is too sharp for 
the outside wall and for the wall of the indentation. 

[![Teknob indentation sequence](/assets/tds3052/knobs/big_knob_indent.jpg)](/assets/tds3052/knobs/big_knob_indent.jpg)
*(Click to enlarge)*

In the real knob, the indentation extends quite a bit more into the front side. The 
final version has this fixed, though 2 coats of paint and some sanding inevitably 
soften the edges a bit.

Let's be clear here: we're talking differences of 0.2 mm!

# Texture and Painting

My earlier experience with 3D printing was with a horrible Creality Ender 3 Pro. I've
since upgraded to a [Bambu Lab P1S](https://us.store.bambulab.com/products/p1s). It has 
been phased out, but that makes them dirt cheap, yet they're still excellent for 
monochrome prints.

It took ages and many tries to find a recipe that makes the knobs look and feel good
yet doesn't require a lot of sanding. It's a combination of printer settings, the right 
paint, paint technique and tools.

Here's what works for me:

* Use a print layer height of 0.08 mm.

  Those with more experience might notice that I had been using the standard 0.2 mm
  in the photo above. Joshua suggested using 0.08 mm instead. I had no idea that was
  possible! The difference is night and day.

* Use a circular pattern for the front of the knob.

  This way, the front of the knob has a uniform appearance from all angles, which makes
  sanding easier.

* Sand only the top, with 300-grit sand paper.

  The front of the knob is slightly curved. When printing, this creates visible
  circular artifacts that can't be hidden with 2 coats of paint, even with a 0.08 mm
  layer.

  The picture below shows this clearly:

  [![Unsanded vs sanded](/assets/tds3052/knobs/unsanded_vs_sanded.jpg)](/assets/tds3052/knobs/unsanded_vs_sanded.jpg)
  *(Click to enlarge)*

  The position of the light accentuates the differences, but even in other
  circumstances it's clearly visible. Both knobs have gotten 2 coats of paint.

  It takes only about one minute of sanding to get rid of these artifacts and 
  the result of the right. Notice that even the right knob has some layer lines, 
  but getting rid of those is a trade-off between perfection, effort, and the 
  possibility of overdoing the sanding and making the result worse.

* Use proper spray painting technique.

  Having never used spray paint before, this took a while to get right. Initially,
  I got tiny bubbles on the front of the knob:

  ![Paint bubbles](/assets/tds3052/knobs/paint_bubbles.jpg)

  These were caused by having way too much paint floating on the top surface.

  I had the knob lying on a letter-sized piece of paper and was afraid to paint
  the floor of my garage, so my movements were limited and too much paint was
  deposited on top of the knob. The proper technique is as follows: start painting
  while pointing left or right of the knob, then move across the object in a swift
  motion. It's also critical that you keep the bottle far enough away from the 
  objects, otherwise too much paint will accumulate in one go. I kept a distance
  of around 15".

  Also try to spray horizontally, with the front of the knob pointing upwards,
  so that the amount of paint on top of the knob is again reduced. To cover all 
  the sides of the knob, you have to spray from 4 different angles, so don't worry 
  about it: that front will get its fair share of paint no matter what.

* Apply multiple coats of paint.

  It's better to spray too little than too much: you can always correct the former
  with an additional coat 15 minutes later.

  Here's how my final knobs looks like after their first paint layer:

  ![Result after 1 coat of paint](/assets/tds3052/knobs/paint_result_after_one_coat.jpg)

  The green PLA is still shining true, but that's ok. The paint layer is thin, it
  will dry quickly, and no bubbles will develop. After ~15 minutes of drying, you'll
  be ready for the second coat that will make the green disappear.

* Create a good setup.

  I started out by having the knob laying on a piece of paper. It just doesn't work:
  not only was it impossible to use the right technique, the close distance from the
  spray paint nozzle to the knob made the knob fly away or turn around.

  The solution was two-fold: a much larger paint station made of a large cardboard
  box, and knob holder painting stand.

  ![Paint station and knob holder painting stand](/assets/tds3052/knobs/paint_station.jpg)

  I went through 2 knob holder iterations. The first one had a solid horizontal surface
  that lay on the cardboard. This was bad for 2 reasons: the paint made it stick
  to the surface, and the filled surface increased the amount of paint that you'd take
  inside your house to a warmer room, and with it the amount of nasty chemicals.

  In the second iteration, the holder has 4 feet that lift it from the surface, and
  the horizontal plane is a thin lattice structure.

* You only need 1 can of spray paint.

  From my local Ace Hardware, I bought a Rust-Oleum Primer and a Rust-Oleum Paint+Primer.
  The initial primer turned out to be unnecessary: the knob looks great with 2 coats
  of the Primer + Paint and even when appling the primer first, you still need 2 coats
  to make the color even.

  The exact type is Rust-Oleum Painters Touch 2X Ultracover Paint+Primer Satin Stone Gray.
  You can [get it at Home Depot for $6.50](https://www.homedepot.com/pep/Rust-Oleum-Painter-s-Touch-2X-12-oz-Satin-Stone-Gray-General-Purpose-Spray-Paint-334086/307244952).

* Ventilation!

  Do yourself a favor and do the spray painting outside or in a well ventilated room.
  At first, I did the painting in a 2 car garage, but even there the chemical smell would
  linger for a whole day. I eventually did the spray painting outside (cold!) but immediately
  moved the holder with the knobs inside to dry them at room temperature.[^can_temp]

  Even inside, it's better to let the knobs dry in a well ventilated room because chemical
  vapors will still be released while drying.

[^can_temp]: I also took the can of spray paint inside as well, to make sure that the paint
             in the can stayed at room temperature too.

* Create more knobs than needed.

  A TDS3000 oscilloscope needs 3 large and 4 small knobs. My holder has room for 9 knobs, 
  so I print and paint 4 large and 5 small ones. This way I pick and choose the best ones,
  though, in practice, there really wasn't much quality difference between them.

# Big Knob Assembly

![Big knob parts with superglue and the knob holder](/assets/tds3052/knobs/superglue.jpg)

The center part of the big knob must be glued into the outside part, which requires a bit of
care. 

* The orientation of the center part is important: the small tab on the center needs to go 
  inside the outside part so that the outer part can rotate while the center part remains
  stationary.
* only a little bit of glue must be applied *on the outside will of the center part*.

  **You need to avoid that any glue ends up at the center bottom of the outer part hole!**

# The End Result

Here's a comparison between my TDS3052[^trig_level] with all original knobs and the TDS3014B
with all new ones:

[^trig_level]: Yes, I know that the TDS3052 has a large knob for the trigger level instead 
               of a small one. I only noticed while writing the blog post.

[![TDS3000 original vs new knobs](/assets/tds3052/knobs/tds3000_orig_vs_new.jpg)](/assets/tds3052/knobs/tds3000_orig_vs_new.jpg)
*(Click to enlarge)*

I'm very happy with the result: the new knobs are gorgeous and look just like the original. 
And with not having collected years of dust and/or finger grime, they're cleaner too. The color 
is slightly off, but the original front panel already has multiple shades of gray; one additional 
shade doesn't detract.

*All words in this blog post were written by a human.*

# References

**Design Files**

If you want to modify the design or export them to a format of choice, use the
original SolidCraft files. You don't even have to install SolidCraft, just 
download the files below, open the [SolidCraft webapp](https://app.solidcraft.io)
(it takes a minute to open), and then open the files:

* [SolidCraft: `teknob.sc`](/assets/tds3052/knobs/teknob.sc)
* [SolidCraft: `knob_holder.sc`](/assets/tds3052/knobs/knob_holder.sc)

STEP files for the 4 models. Any 3D printer should be able to use these:

* [Big knob outside: `teknob_big_outside.step`](/assets/tds3052/knobs/teknob_big_outside.step)
* [Big knob center: `teknob_big_center.step`](/assets/tds3052/knobs/teknob_big_center.step)
* [Small knob: `teknob_small.step`](/assets/tds3052/knobs/teknob_small.step)
* [Knob holder frame: `knob_holder_frame.step`](/assets/tds3052/knobs/knob_holder_frame.step)
* [Knob holder foot: `knob_holder_foot.step`](/assets/tds3052/knobs/knob_holder_foot.step)

3MF files for 4 big knobs and 5 small knobs arranged together. Just load this in your slicer,
set the layer heights as small as possible, and print:

* [3mf file for 4 big and 5 small knobs: `teknobs_4big_5small.3mf`](/assets/tds3052/knobs/teknobs_4big_5small.3mf)

  ![4 big and 5 small knobs](/assets/tds3052/knobs/teknob_4big_5small.jpg)

* [3mf file for the knob holder frame and 4 feet: `knob_holder_frame_4feet.3mf`](/assets/tds3052/knobs/knob_holder_frame_4feet.3mf)

The files are also available on [Printables.com](https://www.printables.com):

* [Tektronix TDS Knobs](https://www.printables.com/model/1945100-tektronix-tds-knobs)

# Footnotes
  

