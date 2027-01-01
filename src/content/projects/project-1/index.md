---
title: "NASA Watts on the Moon Challenge"
description: "First-prize power transmission and storage system for the lunar surface"
date: "September 2024"
demoURL: "https://www.nasa.gov/prizes-challenges-and-crowdsourcing/centennial-challenges/watts-on-the-moon-challenge/"
---

NASA's Watts on the Moon Challenge asked teams to deliver power across the lunar surface, through extreme cold and long stretches of darkness. I was part of the University of California, Santa Barbara team, whose entry, HELPS (High Efficiency Long-Range Power Solution), won the $1 million first prize in September 2024.

![The HELPS transmit and load units inside the vacuum chamber at NASA Glenn Research Center](./vacuum-chamber.jpg)

## The challenge

A lunar base may need to generate power in one place and use it in another, such as a permanently shadowed crater. NASA set that problem as a test: take power from a source that is only on for part of the day, and keep a load supplied from three kilometers away.

In the final round, hardware ran for 48 hours in a vacuum chamber at NASA Glenn Research Center, under the cold and vacuum of the lunar south pole. The score was based on total effective mass, which also penalizes wasted energy, so a system had to be both light and efficient. NASA reported that HELPS had the lowest mass and highest efficiency of all competitors.

## Our entry

HELPS is two battery-backed units joined by a high-voltage transmission line.

- **Transmit end.** Stores energy while the source is on, then uses a DC-to-DC converter to step the battery voltage up to around 800 V for transmission.
- **Transmission line.** A custom aluminum cable, made ultra-thin and ultra-light to keep mass down.
- **Load end.** Steps the voltage back down and charges a second battery, which supplies the load and absorbs its peaks.

Storage at both ends lets the line carry a small, steady flow of power instead of the full peaks. Running it at high voltage keeps the current low, which is what lets such a thin cable carry it without losing much energy along the way.

Temperature was the other half of the problem. The batteries and control electronics work best near room temperature, but the surroundings are extremely cold and a vacuum has no air to carry heat away. Active shutters on the outside of each enclosure open and close to control how much heat it radiates, and heaters add warmth if needed.

## Further reading

[NASA's announcement of the winners](https://www.nasa.gov/news-release/nasa-awards-1-5-million-at-watts-on-the-moon-challenge-finale/)
