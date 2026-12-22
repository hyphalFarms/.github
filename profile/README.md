# Hyphal Farms

**Applied mycology · Willacy County, Texas**  
[The farm](https://hyphalfarms.com/) · [Research library](https://hyphalfarms.com/research) · [Collaborate](https://hyphalfarms.com/#contact)

We’re building a mushroom research farm in the Rio Grande Valley. Our software projects explore how mycelium grows, connects food sources and responds to damage.

## What is a loop worth?

A strand of mycelium can grow toward a new food source or join a nearby branch. The first choice extends the network. The second can keep a route open when a strand breaks.

![Concept diagram. A break isolates the far end of a single path. With a loop, a second path still connects the two ends.](./network.svg)

We gave two simulated networks the same growth budget and cut them in the same place. In [hyphalSim’s seed 42 example](https://github.com/hyphalFarms/hyphalSim#example-run), the network with loops reached **21 of 24 targets** after regrowth. The branching tree reached **14**.

We ran the same simulation with the cut 60 units farther right. The tree finished ahead, **22 to 20**.

[Try a different cut in hyphalSim](https://github.com/hyphalFarms/hyphalSim#compare-branching-with-and-without-fusion)

## Public projects

| Project | Research question |
| --- | --- |
| [hyphalSim](https://github.com/hyphalFarms/hyphalSim) | After a break, which resources stay connected and which require new growth? |
| [mycoVision](https://github.com/hyphalFarms/mycoVision) | How much of the apparent growth between two photographs comes from changes in lighting? |
| [hyphalMemory](https://github.com/hyphalFarms/hyphalMemory) | Can the shape of a network influence where it grows after a food source disappears? |
| [hyphalNet](https://github.com/hyphalFarms/hyphalNet) | When a fungal sensor station reconnects, which observations are still worth sending? |

Our broader research includes environmental sensing and signal transmission through fungal materials.

## Work with us

Have a time-lapse of a colony growing around an obstacle? We’d like to compare the paths it took with the ones our models predict. We also welcome questions from growers and proposals for joint experiments.

[Get in touch](https://hyphalfarms.com/#contact) and choose **Research & collaboration**.
