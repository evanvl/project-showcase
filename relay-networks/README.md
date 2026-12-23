# Disaster-response relay networks

Where should radio repeaters go if a storm takes roads out of service?

A crew can drive to a valley floor and still lose radio contact behind a ridge. A hilltop might have a clear signal but only one road in.

## Two different kinds of reach

Our team maps roads and tests radio paths in Haywood County, North Carolina. We sample elevation along each proposed link using 10-meter USGS terrain data. That tells us where a ridge blocks the line of sight. Road access determines where a crew can actually put a repeater.

## Before and after a storm

In our model, we start with fixed hubs and a budget for repeaters. Once we know which roads are open, we can add a few more at accessible sites. We compare the service each plan provides locally and through chains of radios back to a hub.

Work with a North Carolina fire department on MeshCore repeaters informs the placement questions. My experiments use synthetic networks.

## Could one site explain the whole gain?

To study tradeoffs between placements, I first need to know whether a single unusually well-connected site could account for all the improvement over the fixed hubs.

I used breadth-first search to find the demand points within a set number of radio links from each candidate. I combined that reach with local capacity and disruption probabilities to put an upper bound on each site’s contribution.

A network passes my screen if even the largest bound is smaller than the gain between hubs alone and the best placement. Failing the screen means I can’t rule out a dominant site. It doesn’t prove there is one.

## Checking the implementation

I checked 7,680 reachability results against an independent shortest-path calculation across 512 graph configurations. These were software checks, separate from the placement experiments.

As the networks grew, I adjusted the connection radii to control how densely sites connected. I built the experiment runner and plots, saving exact inputs and checkpoints so we could compare methods on the same networks.

## Three-hop geometry study

57 of the first 60 networks passed my geometry screen. I extended the study by 120 configurations, bringing the total to 180. The screen considered demand within three radio links of each candidate.

## Four-hop joint study

We combined my screen with Caroline’s two tests for what changes when the solver can place fractions of a repeater after a disruption. 18 of 60 cases passed all three tests in this separate design.

S1 · 34 of 60. Allowing fractional placements improved the best objective value.

S2 · 60 of 60. At least one initial placement benefited from that change.

S3 · 29 of 60. No one candidate could account for the entire improvement over hubs alone.

The two studies used different chain designs. These counts describe test networks, not the percentage of people served or the reliability of emergency coverage.

[All projects](../)
