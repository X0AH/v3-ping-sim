[README.md](https://github.com/user-attachments/files/35849303/README.md)
# Starlink V3 Ping Simulator

A live, interactive simulation of what your ping could look like once Starlink's next-generation **V3 satellites** are up and running, with traffic travelling between satellites by laser instead of under the sea through fibre cables.

Built for Minecraft PvP players who want to know which servers they'll be able to play on, and how many game ticks of delay they'll have.

**Live site:** https://x0ah.github.io/v3-ping-sim/

> This is a simulation based on physics and published research. It is not a real measurement, and SpaceX hasn't released all the details of how V3 will work.

---

## What it does

- **Spinning 3D globe**: shows the V3 satellites orbiting and the exact path your data takes: up to space, across laser links, and back down.
- **Live ping**: updates every game tick (50 ms), including the small spikes when Starlink switches satellites every 15 seconds.
- **Minecraft ticks**: under 50 ms is 1 tick, 50–99 is 2, 100–149 is 3, and so on.
- **Any two places**: pick a starting city and a server from 40+ common gaming locations worldwide.
- **Real fibre cables**: if the satellites can't reach a server directly, your data comes down at the best ground station and finishes over real undersea and land fibre cables.
- **Satellite timeline**: try 26 and 52 satellites (launched so far), ~300 and ~1,000 (2027 targets), ~4,000 (my estimate for end of 2027), 15,000 (the FCC-approved limit) and 100,000 (SpaceX's long-term plan).
- **Conditions you can change**: jitter, satellite-switch spikes, evening peak traffic, downloads at home, weather, Wi-Fi vs Ethernet, and trees blocking the dish.
- **Equal-ping finder**: finds the fairest server to fight someone in NA East, Frankfurt or Singapore, whether they're on fibre or Starlink. Click a result to see both routes on the globe.
- **Local ground station option**: shows the cost if laws ever force traffic through a ground station in your own country first.
- **Test mode**: records up to an hour of simulated play and builds a printable report with graphs. You can also copy the raw data into Excel or Google Sheets.

---

## How to use it

1. Open the site.
2. Choose **From** (where you live) and **To** (the server).
3. Pick how many **V3 satellites** are in orbit.
4. Change the **Conditions**, or use a preset like *Friday night ranked*.
5. Watch the ping, ticks and stats. Use the table to compare every server at once.
6. Click **Run test** for a full report you can print or save.

**Controls:** drag to spin the globe, scroll or pinch to zoom, and use the buttons on the globe to turn layers on and off (fibre cables, countries, satellites, names).

---

## How it works (simple version)

- Light travels about **47% faster through space** than through glass fibre, so long trips get much quicker with lasers.
- The satellites orbit at around **350 km**, so going up and down adds only a few milliseconds.
- The simulator finds the **lowest-latency route** through the satellites every 15 seconds, just like Starlink re-routes.
- On top of that it adds the delays real Starlink users see: dish radio delay, jitter, switch spikes, busy-network queues and weather.

---

## Sources

- **Satellite numbers and launches:** SpaceX, FCC filings, and coverage of Starship Flights 14 and 15.
- **Jitter, packet loss and 15-second spikes:** published Starlink measurement studies and the Speedify Starlink Index.
- **Peak-hour delay:** Starlink's own latency report.
- **Weather effects:** university studies of Starlink in rain and storms.
- **Fibre cable routes:** public subsea cable information, checked against typical real-world pings.

Full details are in the **"How the model works"** section at the bottom of the site.

---

## Hosting

The whole site is one file: `index.html`. To update it, replace that file and GitHub Pages refreshes in a minute or two.
