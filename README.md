# Brightleaf Office Network Lab

A small practice office network I built in Cisco Packet Tracer. I used it to solve three help desk tickets. Brightleaf is a made-up tutoring office.

## The network

- 1 router (1841), 1 switch (2950-24), 3 PCs and 1 printer
- The router gives each PC its address with DHCP
- The printer always keeps the same address, so the PCs can find it

| Device | Address |
| --- | --- |
| Router | 192.168.1.1 |
| Printer | 192.168.1.20 |
| PCs | 192.168.1.21 to 192.168.1.23 |

## Tickets

### 1. One computer can't print

- **Cause:** the network cable was unplugged
- **Fix:** plugged it back in
- **Check:** pinging the printer went from 100% loss to 0% loss

![Ticket 1 ping tests](ticket-1.png)

### 2. One computer can't load anything, but its cable is in

- **Cause:** someone had typed in the wrong IP address and gateway
- **Fix:** switched the computer from Static back to DHCP
- **Check:** it got the right address, and pinging the printer had 0% loss
- **Prevention:** don't give volunteers permission to change network settings

![Ticket 2 before the fix](ticket-2-before.png)
![Ticket 2 after the fix](ticket-2-after.png)

### 3. The whole office has no internet, but printing works

- **How I narrowed it down:** everyone was affected, so I checked the router, which they all share
- **Cause:** the router's port was turned off
- **Fix:** turned the port back on
- **Check:** pinging the router went from 100% loss to 0% loss
- **Prevention:** technicians should test the connection before they leave

![Ticket 3 ping tests](ticket-3.png)

## What I learned

- Ask first: is it one person or everyone, and what changed?
- Use `ipconfig` and `ping` to find where the problem is
- Always test again after a fix

## Use of AI

I used Claude to play the office staff, guide me through the setup and help with this write-up. I built the network, ran the tests and made the fixes in Packet Tracer.

## Open it yourself

Download `brightleaf-office.pkt` and open it in Cisco Packet Tracer.
