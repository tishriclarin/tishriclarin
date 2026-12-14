# VSS-IT Platforms

[**Browse the public software catalog →**](https://tishriclarin.github.io/catalog/)

Find software by type, purpose and development milestone. The catalog links to public project summaries; private source repositories remain private.

This repository represents the core platforms being developed for ISP operations, network infrastructure, and digital media services.
These systems are designed to work together as a unified stack for managing subscribers, network access, billing, and content delivery.
 

## Core Platforms

### SystemT
ISP-grade operations platform designed for:

- Subscriber Management
- Billing & Invoicing
- Inventory & Asset Tracking
- Job Orders & Field Operations
- Role-Based Access Control (RBAC)


### StarStream
IPTV platform for content delivery and digital media distribution:

- Live TV streaming
- Video-on-demand (VOD)
- Channel management
- Android TV / Mobile client
- Secure streaming architecture


### Radius-Core
Authentication and AAA platform for ISP networks:

- RADIUS authentication (PPPoE, DHCP Option 82)
- Session control and account validation
- Integration with billing systems
- Policy enforcement for network access
- A C language software, built from ground up to a fully functioning radius server.


### VisionDNS
DNS and network intelligence platform:

- DNS resolution and control
- Traffic routing and filtering
- Network-level policy enforcement
- Integration with ISP infrastructure


## Historical architecture notes

These notes describe earlier designs. Use the catalog for current product descriptions and milestone status.

- Backend: PHP (Stored Procedure Driven)
- Database: MariaDB
- Frontend: React (Vite + TypeScript)

### Mobile Applications
- SystemT Apps: Flutter (Technician + Customer)
- StarStream Client: Kotlin (Android / TV)

### Network Stack
- MikroTik (BGP, OSPF, Routing)
- RADIUS (Radius-Core)
- DNS (VisionDNS)
- IPTV Delivery (StarStream)


## Repository Structure

### SystemT
- systemt-api → Core backend
- systemt-web → Admin dashboard
- systemt-db → Schema & procedures
- systemt-mobile-tech → Technician app (Flutter)
- systemt-mobile-customer → Customer app (Flutter)

### Other Platforms
- starstream → IPTV platform (Kotlin client)
- radius-core → Authentication / AAA system
- visiondns → DNS and network control platform


## Platform Stack

- Access Layer → Radius-Core  
- Control Layer → VisionDNS  
- Operations Layer → SystemT  
- Media Delivery → StarStream  



## Focus

These platforms are built with a strong emphasis on:

- Data integrity via stored procedures
- Strict access control (RBAC + data policies)
- Scalable billing and provisioning systems
- Network-aware architecture (RADIUS, DNS, IPTV)
- Minimal dependency and high-control design


## Direction

The goal is to build a fully integrated infrastructure stack capable of supporting:

- ISP operations at scale
- Automated billing and provisioning
- Secure network access control
- Distributed media and IPTV services


## Independent mail infrastructure

- [Hermes Express Mail (HEM)](https://github.com/tishriclarin/tishriclarin.github.io/blob/main/projects/README.md#hermes-mail) — security-first native email client.
- [Hermes Express Mail Server (HEMS)](https://github.com/tishriclarin/hems) — verified Stalwart fork, independent Rust-first mail infrastructure; audit and integration pending.
- [HEMS development page](https://tishriclarin.github.io/hems/) · [VSS-IT portfolio](https://tishriclarin.github.io/)