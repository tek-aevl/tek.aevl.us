This is the source code to tek.aevl.us
This site runs on a combination of open-source tools, practical experience, and selective automation. The primary goals are reliability, keeping strict control over data, and continuous refinement.

The architecture behind the scenes spans everything from lightweight Linux distributions to heavy-duty enterprise systems. Over time, the setup has evolved to include various Windows environments and storage platforms, driven by a desire to understand how systems actually behave through direct, hands-on interaction.

Operating as an active, living testbed, the current infrastructure includes:

A mix of Linux and virtualization platforms distributed across several hosts
Private networking and secure remote access layers
Self-hosted communication and application services
Custom DNS routing, traffic filtering, and service hardening mechanisms

Featured Projects

Primarily fun Ultimate Mass Update umupdate (https://github.com/tek-aevl/umupdate) — A modular Bash maintenance framework for automating system updates, flatpak/snap refreshes, technitium updating, pihole update w/ log trimming, and health checks across heterogeneous Linux and FreeBSD fleets.

Core services operate independently under strict control. Rather than relying on background automation, system consistency and routine maintenance are driven by custom-developed scripts, invoked on demand to ensure stability and adapt the infrastructure as needed.

Capabilities

Architecting and maintaining independent, federated platforms
Managing distributed nodes across core internal infrastructure
Engineering custom, on-demand scripts for precise operational control and maintenance
Executing system recovery, live migrations, and targeted performance tuning

Additional Notes

The same problem-solving approach extends beyond software—focused on diagnosing issues, iterating on solutions, and improving systems over time.
