**Digital Library Management System — CPU Scheduling Simulator**

A CPU scheduling simulator built for an Operating Systems course. Models digital library server operations (Book Search, Book Download, User Authentication, Database Update) as CPU processes and simulates how an OS scheduler would handle them.

**Implements 4 algorithms:**
- FCFS — First Come First Serve
- SJF — Shortest Job First
- Round Robin — with configurable time quantum
- Priority Scheduling

**Two interfaces:**
- C terminal program (compile with `make`, run on Linux/WSL)
- Web GUI — open `index.html` in any browser, no install needed

**Features:** Gantt chart visualization, performance metrics (WT, TAT, RT, CPU utilization, throughput), side-by-side algorithm comparison, CSV and PDF export, dark mode.

Built with C, HTML, CSS, and vanilla JavaScript — no frameworks or external libraries.
