# Godavari Delta — river, barrage and canal simulator

A live 3D map of the lower Godavari, from the Papi Hills and Polavaram past Rajamahendravaram to the Sir Arthur Cotton Barrage at Dowleswaram, the Eastern, Central and Western delta canals, and the branches that carry the rest to the Bay of Bengal.

**Open it:** https://mv-srikanth.github.io/godavari-delta/

## What you can do

- Play a water year and watch the monsoon arrive, the canals fill and close, and the river run brown with silt
- Raise a flood, close a head sluice, stop the lift pumps, or follow one drop of water to the sea
- Replay the floods of 1986 and 2022, see the delta before the anicut (1852) or with Polavaram complete
- Switch views: the delta, flow, canal systems, and a crop map (paddy, coconut, banana, sugarcane, fish and shrimp ponds, mangroves)
- Read the dashboard: the year's flow at the barrage (drag it to change the date), where today's water goes, and a crop calendar
- Tap any river, canal, structure or crop for its figures and a chart of its year

## How it is made

One self-contained HTML file with no libraries: WebGL2 for the relief, water and 3D blocks, and a 2D canvas for the lines and names. It needs a browser with WebGL2.

Coastline and river courses are survey data (GSHHG, WDBII), refined with the Godavari River Basin Atlas (2025); delta heights come from the Central Ground Water Board's aquifer mapping report; canal figures from the expert committee report on the Godavari delta; crop water needs from FAO. Canal alignments, crop areas and town buildings are drawn to be representative, not surveyed. The **About** panel in the page lists every source and every assumption.

## Run it locally

Download `index.html` and open it in a browser. Nothing to install.
