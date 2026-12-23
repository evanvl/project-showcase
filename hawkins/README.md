# Hawkins Subsurface Energy Lab

I study how water moves through fractures. In Adam J. Hawkins’s group, I built a Python teaching model and tested temperature-responsive microgels in the lab.

## Active tracer microgels

When water follows one easy path between geothermal wells, it can cool that path while much of the rock stays hot. Our lab studies whether swollen microgels can divert some of that flow.

## Heating a granite fracture

I built a heated fracture model with insulation, heat spreaders and a PID controller, then ran thermal stress tests to study tracer stability and transport. In our group’s granite experiment, a narrow channel gave water a shortcut through a gap of about 0.8 mm between two slabs.

In Run 01-06, the outlet temperature fell about 3.5 °C below baseline. After the team injected DTG-2043, it recovered about 2 °C. The pressure difference rose from about 120 Pa to above the sensor’s 498 Pa limit.

Some other runs showed washout. This experiment does not establish that particles can provide the selective flow control modeled at 300 °C in Strata.

## Fracture-flow teaching model

A small change in the gap between two rock faces can make a big difference to water flow. I built a teaching model that lets a student change that gap and see the hydraulic effect in isolation.

I represented a fracture with two idealized geometries: parallel plates and a rectangular channel. The user can change the pressure difference, aperture and channel dimensions, then compare the flow rate and hydraulic resistance.

## What the equations teach

For ideal laminar flow between wide plates, keeping the pressure drop, fluid properties, length and width fixed makes flow proportional to the cube of the gap. Doubling the gap gives eight times the flow. A finite rectangular channel adds the influence of the side walls.

[Stanford Geothermal Workshop abstract and authors](https://pangea.stanford.edu/ERE/db/GeoConf/Abstract.php?PaperID=9772)

[All projects](../)
