# OPSE - OSINT People Search Engine

## What is OPSE?

OPSE is a semi-automated tool allowing people to do OSINT. It is developed as a framework to improve modularity, by adding plugins.

## How does OPSE work?

When started, the core of OPSE is looking for plugins in its tree, to execute them during the research.
Each plugin is implemented as a Tool: it takes entry data and return a profile (even if the profile contains only one added data). The profiles founded can be merge or dropped by the user and then a re-run is realized on the new merged profiles, with the new data.

## Which are the limits of OPSE

OPSE comes with native GUI and natives plugins. However, plugins can be time consuming to develop so too few have been implemented. The consequences are the limited amount of collected data and therefore the limited production of profiles.