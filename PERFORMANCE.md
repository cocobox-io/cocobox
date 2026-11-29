# Performance

Cocobox handles 150 agents at once and stays smooth: in the 3D office, the
sidebar, the tab strip and the chat.

- **Office (3D):** 60 fps up to 200 agents, 43 fps at 300.
- **Every tab busy:** 59.9 fps at 150 tabs, 41 of them streaming at once; 55.6 fps at 200.
- **Switching tabs:** 21 ms median or less up to 100 tabs, 45 ms at 300.

Measured on Cocobox 0.14.14, one run, at load levels we chose. Full tables, how
we measured, and what the numbers don't cover:
**[cocobox.io/performance](https://cocobox.io/performance/)**
