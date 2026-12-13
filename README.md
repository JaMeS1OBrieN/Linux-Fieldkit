# Linux Fieldkit

An offline, browser-based Linux learning application inspired by the concepts shown in the supplied video.

## Run
Open `index.html` in a modern browser. No build step, dependencies, API keys or backend are required.

## Modules
- Overview of fictional sample network activity.
- Socket lab with filtering and raw `ss -tunap` output import for manual interpretation.
- Schematic endpoint relationship map.
- Local binary header inspector for ELF, PE and Mach-O signatures. It reads a selected file in the browser and never executes or uploads it.
- Learning path with Linux commands and practical challenges.

## Safety and scope
All connection data is fictional. The app does not scan networks, geolocate real people, execute binaries, or provide a malware verdict. The socket importer is a learning aid, not a complete parser for every Linux distribution.