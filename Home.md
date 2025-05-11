# Project Overview

## What is pi_Sage?

**pi_Sage** is a lightweight, containerized cybersecurity analysis tool designed to help users perform quick and insightful network scans using `nmap`, with results processed and visualized through a modern web interface. Built with a modular backend in Node.js and a responsive frontend using Vue + Vite, pi_Sage bridges the gap between powerful CLI tools and user-friendly interfaces.

The project emphasizes portability and developer ease-of-use by leveraging Docker, allowing users to spin up the entire application with minimal local setup. It’s designed for students, ethical hackers, sysadmins, and security enthusiasts who want a fast, understandable way to analyze network targets.

---

## Key Features

- **Nmap Integration**  
  Easily initiate customizable `nmap` scans with commonly-used flags (e.g. `-T4 -sV -F`) via a simple web UI.

- **XML to JSON Conversion**  
  Automatically parses `nmap`’s XML output into clean, structured JSON for display and further processing.

- **Full Web Interface**  
  Modern Vue-based frontend built with Vite and TypeScript for speed, clarity, and reactivity.

- **Containerized Deployment**  
  Entire app runs in Docker, making it OS-agnostic and easy to deploy or move between systems.

- **Modular Backend**  
  Backend written in Node.js using `child_process` for running external tools, with support for future expansions (e.g., different tools or data visualizations).

- **Designed for Local Use**  
  Database and scan data are stored within the container by default, minimizing permissions or setup issues.

- **Future Enhancements** *(roadmap items)*  
  Plans to include advanced visualizations, historical scan tracking, and support for additional tools like `whois` or `traceroute`.

---

## Target Use Cases

- **Security Students & Educators**  
  Great for learning the basics of network scanning, interpreting scan output, and exploring DevOps tooling.

- **Ethical Hackers & Penetration Testers**  
  Provides a convenient front-end to quickly run and inspect `nmap` scans without needing to remember complex flag combinations.

- **System Administrators**  
  Quickly assess systems or networks from a browser-based dashboard instead of relying on terminal-only tooling.

- **Docker Enthusiasts & DevOps Learners**  
  pi_Sage is a great learning tool for Docker-based development workflows, bridging front-end, back-end, and system scripting.

- **Cross-Platform Developers**  
  Works on Windows, Linux, or WSL with identical containerized setups, minimizing cross-platform headaches.