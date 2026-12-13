# Linux Fieldkit

A browser-based Linux and systems learning lab. Linux Fieldkit turns concepts around networking, command-line diagnostics and executable file formats into small interactive exercises.

It is designed as a hands-on learning project: explore the sample data, inspect the output, then try the challenges and connect what you see to real Linux commands.

## What you can explore

### Network overview
- Explore a dashboard populated with fictional network activity.
- Get familiar with the kinds of details administrators look at when investigating connections.

### Socket lab
- Filter and inspect sample network connections.
- Import raw output from `ss -tunap` for manual interpretation.
- Practise recognising local and remote addresses, ports, protocols and process information.

### Endpoint map
- View a schematic representation of relationships between sample endpoints.
- Use it to think about how devices and services communicate.

### Binary inspector
- Select a local file and inspect its header bytes in your browser.
- Learn to recognise common ELF, PE and Mach-O file signatures.
- The selected file is read locally; it is not uploaded or executed.

### Learning path
- Review useful Linux commands and their purpose.
- Work through practical challenges that reinforce the concepts covered in the lab.

## Getting started

1. Open the repository's `index.html` file, or launch the deployed GitHub Pages site once Pages is enabled.
2. Open it in a modern browser.
3. Choose a module and start exploring.

No installation, build process, API key or backend server is required.

## Useful Linux commands to practise

| Command | What it helps you inspect |
| --- | --- |
| `ip addr` | Network interfaces and IP addresses |
| `ip route` | Routing table and default route |
| `ss -tunap` | TCP/UDP sockets and associated processes |
| `file` | Identifies the type of a file |
| `readelf -h` | Displays the ELF file header |

These commands are intended to be practised on a Linux system. The browser app provides a learning environment; it does not run Linux commands on your device.

## What you'll learn

- How network connections are represented.
- The difference between local and remote endpoints.
- How ports and protocols help identify network services.
- How to interpret basic socket information.
- What executable file formats are and how their headers identify them.
- How command-line tools help with system investigation.

## Technology

- HTML
- CSS
- JavaScript
- Browser File API for local file inspection

The app is a self-contained browser project and does not require a separate application server.

## Safety and limitations

- Network activity shown in the app is fictional sample data.
- The app does not scan networks or collect live connection information.
- The endpoint map is schematic, not a live network map.
- The binary inspector reads file information only. It does not execute files or provide a malware verdict.
- The `ss` output importer is a learning aid, not a complete parser for every Linux distribution or output variation.

Only inspect files you have permission to access.

## Ideas for future development

- Add more realistic network troubleshooting scenarios.
- Build guided exercises for DNS, routing, TCP and UDP.
- Improve parsing and validation of imported socket output.
- Add more binary-format explanations and byte-by-byte examples.
- Introduce progressively harder troubleshooting missions.

## Project purpose

Linux Fieldkit is an educational project for developing practical Linux, networking and systems knowledge through experimentation. It is a learning prototype, not a replacement for real system-administration tools.
