---
layout: post
title: Great Looking Tektronix TDS Oscilloscope Replacement Knobs
date:   2026-12-05 00:00:00 -1000
categories:
---

* TOC
{:toc}

# Introduction

When I repair old test equipment, not only do I want to unit to work again, but
I also want it too look as good as it possible can. One of the most common issues
with units bought on eBay or at flea markets are missing knobs.

My TDS3014B as no exception: in addition to a smashed screen, all the rotation
knobs were gone.

Replacements can be bought from Tektronix for around $10 per knob or, if you're
lucky, on eBay. I once saw a full set of 7 knobs for $40 which is almost reasonable
but still too much.

The obvious alternative is to make them yourself with a 3D printer.

Of course, I'm not the first one to do this; there is long thread on EEVblog dedicated
to make them for all kinds of brands and units, and you can find 3D models on sites
such as [Printables.com](https://www.printables.com). 

The problem is: they just don't look good enough. I want them to look just like the
real thing, or at least close enough to trick people into thinking that they're original.

The author of [these knobs](https://www.printables.com/model/666983-best-tektronix-knob-probably-ruedas-tektronix)
claims they're the *best Tektronix knobs (probably)* out there:

![Printables - Probably best knobs](/assets/tds3052/knobs/printables_best_knobs.jpg)

One can forgive the incorrect color, paint can solve that, but the design is just wrong.

[This *Better Tektronix knob*](https://www.printables.com/model/914585-better-tektronix-knob) 
is indeed better:

![Printables - Small knob](/assets/tds3052/knobs/printbles_small_knob.jpg)

I tried it, painted it, and it comes close. But the knob indentations are round
instead of square and they don't flow over into the front of the knob. If you didn't know 
any better, you could be tricked, but... not good enough for me.

I want buttons that are so close to the original than the only thing that gives it away
is that they're only slightly off color, and maybe with a different feel to it. 

This is the result:

![Tektronix TDS knob: original vs new closeup](/assets/tds3052/knobs/knob_orig_vs_new_closeup.jpg)

In this close-up zoom under a bright light, you can see some minor imperfections, but 
under normal conditions and viewing distance, they looks like the real thing:

![Tektronix TDS knob: original vs new](/assets/tds3052/knobs/knob_orig_vs_new.jpg)

In the picture above, I'm still mixing the original and new knobs, but that's just for
comparison. One of my TDS3000 scopes will get all original buttons, the other only
new buttons so that the difference is even less obvious.

# From FreeCAD to SolidCraft

Since I couldn't find any model that was good enough, a DIY design was the next option. 
I've spent probably a hundred hours on FreeCAD when designing my LED ball, many of those
in frustration, but even then I never go the hang of it and in the end I scripted most 
of the design with the horribly inconsistent FreeCAD Python API.

For my second LED cube, I used [Onshape](https://www.onshape.com/en/) instead. It was a 
revelation and made me realize that maybe I wasn't the problem after all. But Onshape is 
a commerical tool, and while it's free for non-commercial use, I'd still prefer something 
open.

Enters the stage: [SolidCraft](https://solidcraft.io).

[![SolidCraft](/assets/tds3052/knobs/solidcraft.jpg)](/assets/tds3052/knobs/solidcraft.jpg)
*(Click to enlarge)*

SolidCraft is one of the many new AI-coded software tools[^mitcad]. Many of those are of questionable 
quality, a pretty looking GUI with little substance and no developer community behind
it. SolidCraft is different: in the less than 2 months (!) since it was started, it has
seen an astonishing 29,000 GitHub commits[^github_overload]. It has a GUI that closely resembles 
Fusion360, uses a Rust translation of SMLib, a decades old commerical geometric modelling kernel 
that was recently made open source, and works for PC, Mac, Linux and, like Onshape, as a web 
application. Despite its young age, it far exceeds the needs of a CAD noob like yours truly.

[^mitcad]: [Mitcad](https://mitcad.org) is another AI-coded open-source parametric 3D CAD 
           application that going neck against SolidCraft. Go to their respective websites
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

*I wish there were something like SolidCraft that was coded without AI, but when Linux and
FreeCAD have embraced AI contributions, I think that train has left the station.*

# Le Big Small Knob and a Small One Too

I used that better small knob design to get some dimensions and design ideas and went to work.
A lot of trial and error later, I ended with this:

[![Teknob Big](/assets/tds3052/knobs/teknob_big.png)](/assets/tds3052/knobs/teknob_big.png)
*(Click to enlarge)*

The original TDS knobs have a center shaft that sticks 1 mm out of the bottom
plane. When mounted on the scope, the shaft prevents that the main bottom of the knob 
presses against the front panel.

One could achieve the same result by limiting the depth of the shaft hole in the main
knob body so that the scope shaft doesn't go deeper, but I decided to stay true to
the original design:

![Teknob Big Center Shaft](/assets/tds3052/knobs/teknob_big_center_shaft.png)

A consequency is that big knob consists of 2 parts.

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

I spent way too much time on getting the details of the knob indentations right. In
the picture below, the real Tektronix knob is on the right. In the left knob, the
indentation, marked in red, is too deep. That's fixed in the knob next to it, but
the transistion from the side wall to the front (blue rectangle) is too sharp for 
the outside wall and for the wall of the indentation. 

[![Teknob indentation sequence](/assets/tds3052/knobs/big_knob_indent.jpg)](/assets/tds3052/knobs/big_knob_indent.jpg)
*(Click to enlarge)*

In the real knob, the indentation extends quite a bit more into the front side. The 
final version has this fixed, though 2 layers of paint and some sanding inevitably 
soften the edges a bit.

Let's be clear here: we're talking differences of 0.2 mm!

# Texture and Painting

My earlier experience with 3D printing was with a horrible Creality Ender 3D Pro. I've
since upgraded to a [Bambu Lab P1S](https://us.store.bambulab.com/products/p1s). It has 
been phased out, but that makes them dirt cheap, yet they're still excellent for 
monochrome prints.

It took ages and many tries to find a recipe that makes the button look and feel good
yet doesn't require a lot of sanding. It's a combination of printer settings, the right 
paint, paint technique and tools.

Here's what works for me:

* Use a print layer height of 0.08 mm.

  Those with more experience might notice that I had been using the standard 0.2 mm
  in the photo above. Joshua suggested using 0.08 mm instead. I had no idea that was
  possible! The difference is night and day.

* Sand only the top with 300 grit sand paper.

  The front of the knob is slighly curved. When printing, this creates visible
  circular artifacts that can't be hidden with 2 layers of paint, even with a 0.08mm
  layer.

  The picture below shows this clearly:

  [![Unsanded vs sanded](/assets/tds3052/knobs/unsanded_vs_sanded.jpg)](/assets/tds3052/knobs/unsanded_vs_sanded.jpg)
  *Click to enlarge)*

  The position of the light accentuates the differences, but even in other
  circumstances it's clearly visible. Both knobs have gotten 2 layers of paint.

  It takes only about one minute of sanding to get rid of theses artifacts and 
  the result of the right. Notice that even the right knob has some layer lines, 
  but getting rid of those is a trade-off between perfection, effort, and the 
  possibility of overdoing the sanding and making the result worse.

* Use proper spray painting technique.

  Having never use spray paint before, this took a while to get right. Initially,
  it get tiny bubbles on the front of the knob:

  ![Paint bubbles](/assets/tds3052/knobs/paint_bubbles.jpg)

  These were caused by having way too much paint floating on the top surface.

  I had the knob laying on a letter-sized piece of paper and was afraid to paint
  the floor of my garage, so my movements were limited and too much paint was
  deposited on the knob. The proper technique is as follows: start painting
  while pointing left or right of the knob, then move across the object in swift
  motion.

  Also try to spray horizontally, with the front of the knob pointing upwards,
  so that the amount of paint on the knob is reduced. To cover all the sides of the
  knob, you have to spray from 4 different angles, so don't worry about it: that
  front will get its fair share of paint no matter what.

* Apply multiple coats of paint.

  It's better to spray too little than too much: you can always correct the latter
  with an additional coat 10 minutes later.

  Here's how my final knobs looks like after their first paint layer:

  ![Result after 1 coat of paint](/assets/tds3052/knobs/paint_result_after_one_coat.jpg)

  The green PLA is still shinging true, but that's ok. The paint layer is thin, it
  will dry quickly, and no bubbles will develop. After ~15 minutes of drying, you'll
  be ready for the second coat that will make the green disappear.

* Create a good setup.

  I started out by having the knob laying on a piece of paper. It just doesn't work:
  not only was it impossible to use the right technique, the close distance from the
  spray paint nozzle to the knob made the knob fly away or turn around.

  The solution was two-fold: a much larger paint stations made of a large cardboard
  box, and knob holder painting stand.

  ![Paint station and knob holder painting stand](/assets/tds3052/knobs/paint_station.jpg)

  I went through 2 knob holder iterations. The first one had a filled horizontal surface
  that lay on the carton board. This was bad for 2 reasons: the paint made it stick
  to the surface, and the filled surface increased the amount of paint that you'd take
  inside a warmer room, and with it the amount of nasty chemicals.

  In the second iteration, the holder has 4 feet that lifts it from the surface, and
  the horizontal plane is a lattice structure.

* You only need 1 spray paint bottle.

  From my local Ace Hardware, I bought a Rust-Oleum Primer and a Rust-Oleum Paint+Primer.
  The initial primer turned out to be unnecessary: the knob looks great with 2 layers
  of the Primer + Paint and even when apply the primer first, you still need 2 layers
  to make the color even.

  The exact type is Rust-Oleum Painters Touch 2X Ultracover Paint+Primer Satin Stone Gray.
  You can [get it at Home Depot for $6.50](https://www.homedepot.com/pep/Rust-Oleum-Painter-s-Touch-2X-12-oz-Satin-Stone-Gray-General-Purpose-Spray-Paint-334086/307244952).

* Ventilation!
  

*All words in this blog post were written by a human.*

# References

**Design Files**

If you want to modify the design or export them to a format of choice, use the
original SolidCraft files. You don't even have to install SolidCraft, just 
download the files below, open the [SolidCraft webapp](https://app.solidcraft.io)
(it takes a minute to open), and then open files below:

* [SolidCraft: `teknob.sc`](/assets/tds3052/knobs/teknob.sc)
* [SolidCraft: `knob_holder.sc`](/assets/tds3052/knobs/knob_holder.sc)



* [3mf file for 4 big and 5 small knobs: `teknobs_4big_5small.emf`](/assets/tds3052/knobs/teknobs_4big_5small.3mf)

# Footnotes
  

