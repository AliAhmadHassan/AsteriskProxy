# AsteriskProxy

Integration layer between an Asterisk PBX and a predictive dialer. This project exposes a small TCP proxy that logs in to the Asterisk Manager Interface (AMI), listens to call events, and forwards only the relevant ones to dialer clients. It also accepts AMI actions from those clients and relays them back to Asterisk. The result is a thin, fast, event-driven bridge that lets a dialer react to call state changes in near real time.

## Why this exists
Predictive dialers need immediate call-state signals to match available agents, open CRM screens, and manage call flows. Asterisk AMI speaks a text protocol over TCP, but dialer clients often want a simpler stream of curated events. This solution provides:
- A stable TCP endpoint for dialer systems.
- Filtering and normalization of AMI events.
- Optional CRM/DB enrichment when calls are bridged to an agent.

## Architecture
```
Dialer Client(s)
      |
      |  TCP (actions + events)
      v
 AsteriskProxy
      |
      |  AMI (TCP)
      v
 Asterisk PBX
```

Core behavior:
- On startup, connects to AMI and authenticates.
- Continuously reads AMI frames, splits by blank-line boundaries, and filters event types.
- Forwards selected events to connected clients.
- Accepts client commands and relays them to AMI (with ActionID if missing).

## Projects in the solution
- `Asterisk.Server`  
  Console host for the proxy. Useful for running interactively during development or debugging.

- `Asterisk.Service`  
  Windows Service host for production use. Runs the same proxy logic as a long-lived service.

- `Asterisk.Client`  
  Extended proxy variant that integrates with a CRM/database. When a `Bridge` event arrives, it extracts the agent extension and caller ID, looks up a record (via external `Silver.BLL/DAL/DTO` assemblies), and updates the agent's CRM URL.

## Notable implementation details
- Raw TCP + AMI protocol handling using `TcpClient`, `NetworkStream`, and regex frame parsing.
- Asynchronous listeners to avoid blocking the AMI reader while accepting dialer connections.
- Event filtering (e.g., `Newstate`, `Bridge`, `Hangup`, `QueueMember`, `PeerStatus`) to keep the client feed focused.
- Windows Event Log usage for fault reporting in long-running processes.

## Configuration
All projects use `App.config` for runtime settings. Typical keys:
- `application.asterisk.user` / `application.asterisk.secret`
- `application.asterisk.ip` / `application.asterisk.porta`
- `application.server.porta` (local TCP port for dialer clients)
- `application.url.crm` (used by `Asterisk.Client`)

Note: Current configs include environment-specific IPs and credentials. Replace with safe values before publishing.

## Tech stack
- C# / .NET Framework 4.0
- Windows Services (`System.ServiceProcess`)
- Asterisk AMI over TCP
- External business/data layers (`Silver.BLL`, `Silver.DAL`, `Silver.DTO`) in the client variant

## What to highlight in a review
- Low-latency event-driven integration with a telephony backend.
- Clean separation of hosts (console vs. service) from the core AMI proxy logic.
- Practical AMI parsing, filtering, and relay of both events and actions.
- Real-world CRM linkage triggered by telephony events.
