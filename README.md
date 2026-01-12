# Terminal-Based Helpdesk Diagnostics Lab

## Objective
Practice basic Tier-1 helpdesk diagnostic commands using the macOS terminal.

## Tools Used
- macOS Terminal
- ping
- ifconfig
- traceroute

## Steps Completed

 Step 1: Network Connectivity Test
Command used:
ping 8.8.8.8

Purpose:
Tests connectivity to Google DNS to verify internet access.

Screenshot:
step1_ping.png

---

 Step 2: Network Interface Check
Command used:
ifconfig

Purpose:
Displays network interfaces and IP address information.

Screenshot:
step2_ifconfig.png

---

 Step 3: Route Tracing
Command used:
traceroute 8.8.8.8

Purpose:
Shows the path packets take to reach a destination.

---

Step 4: Disk Health and Storage Check

Command used: df -h

Purpose:
Checks available disk space to identify potential storage-related issues that could affect system performance.

Command used: diskutil list

Purpose:
Lists all detected disks and partitions to verify disk structure and availability.

Command used: diskutil info /

Purpose:
Displays detailed information about the primary system disk.

---

Step 5: DNS Resolution Issue

Command used: nslookup google.com

Purpose:
Tests whether DNS servers can correctly resolve domain names.

Command used: dig google.com

Purpose:
Provides detailed DNS query information useful for troubleshooting name resolution issues.

Command used: ping google.com

Purpose:
Verifies network connectivity using a domain name instead of an IP address.

---

Step 6: System Information Verification

Command used: uname -a

Purpose:
Displays system kernel and architecture information.

Command used: sw_vers

Purpose:
Shows macOS version details.

Command used: uptime

Purpose:
Displays system uptime and load averages to help assess system performance.
Screenshot:
step3_traceroute.png
