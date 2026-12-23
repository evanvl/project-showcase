# Strata Reservoir Explorer

How much net electricity can an enhanced geothermal reservoir deliver?

![Seven well laterals crossing the synthetic F012 fracture network](f012.webp)

## The easiest path can cool first.

Water takes the easiest route between wells. If too much of it follows one short fracture path, that path can cool while the rock a little farther away is still hot.

In an enhanced geothermal system, water circulates through fractures in hot rock and carries heat back to the surface. A plant converts some of that heat to electricity. I wanted to know whether redirecting the water could recover enough extra energy to justify the pumping and intervention.

I started with a three-well layout. Now I compare designs by asking how much power each can sustain for 30 years. I use FLEX, a schedule that lets net power vary by up to 5% above or below a firm target each quarter.

On two simulated fracture networks, F010 and F012, a hypothetical microgel controller raised average net power by 43% and 44% with flow-driven widening enabled. The model gives me control over individual flow paths that I don’t yet know how to achieve in a real well.

I developed Strata independently with AI assistance. I tested the interface and benchmarked numerical routines. A Python solver powers the calculations, an Angular/Electron workbench ties the decisions together, and a standalone browser version makes saved studies easier to explore.

[All projects](../)
