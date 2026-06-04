# Proxmox-infrastructure

Current Server build and its uses

Infratructure explanation

Designed and operate a self-hosted infrastructure environment on enterprise Dell hardware with Proxmox VE as the hypervisor. The platform supports a range of services including media delivery, storage, authentication, networking, and application hosting—all running in virtual machines and containers.

The architecture prioritizes reliability, security, and scalability. Core implementations include RAID-protected storage, network segmentation, centralized authentication, reverse proxy access, and automated service management.


Hardware Platform

The infrastructure runs on a Dell PowerEdge R730XD with Proxmox VE 8, serving as the foundation for virtualization, storage, networking, and application hosting. It's sized to handle multiple concurrent workloads while maintaining reliability, scalability, and efficient resource utilization.

Component	Specification
Server Platform	Dell PowerEdge R730XD
Processors	2 × Intel Xeon E5-2697A v4 (32 cores total)
Memory	128 GB DDR4 ECC
Storage	22-drive enterprise storage array
Networking	10Gb Fiber
Internet	2.5 Gbps Symmetrical Fiber
Hypervisor	Proxmox VE 8
Boot Device	NVMe SSD (Clover EFI)
Role in Environment

This platform hosts virtualized services spanning media streaming, DNS infrastructure, authentication, storage systems, application hosting, and game server management. Resource allocation, storage redundancy, and service isolation are all designed to maximize uptime while keeping administration straightforward.


Storage Architecture

Storage is built on enterprise-grade RAID configurations to deliver redundancy, performance, and scalability. High-capacity SAS drives handle media files and long-term data retention, while SSD-backed pools support virtual machines that demand faster I/O.

The environment has evolved through several storage expansions and RAID migrations—upgrading fault tolerance and scaling capacity without disrupting services.
Current status

Raid 1 4x Drives  SAS SSD 1,787.50GB
Raid 5 12x Drives 14,524.25GB ---- UPGRADING TO RAID 6 21x drives expected 22,000GB

Network Architecture

Built for performance and security, the network leverages a 2.5 Gbps fiber uplink and a 10Gb internal backbone connecting the Proxmox host to core services. DNS resolution and filtering are managed centrally using Pi-hole and Unbound.

Remote access is secured via WireGuard VPN, while external traffic is routed through a Traefik reverse proxy with enforced SSL and unified authentication. The architecture isolates services across dedicated VMs and containers to enhance reliability and streamline management.

Service Ecosystem

The infrastructure hosts a diverse suite of self-managed services covering media delivery, storage, authentication, DNS, application hosting, and game server administration. Workloads are deployed across dedicated virtual machines and containers within Proxmox VE, ensuring isolation, independent maintenance, and the ability to scale components as needed.

Core services include:

Media: Jellyfin with GPU-accelerated transcoding.
Storage: Nextcloud for private cloud synchronization.
Network: Pi-hole and Unbound for DNS filtering and resolution.
Identity: Centralized authentication via LDAP and Single Sign-On (SSO).
Applications: A Docker environment for streamlined deployment of auxiliary services.
Game server management is handled through the Pelican Panel, which centralizes the administration of multiple game instances. All services are unified under a reverse proxy architecture that manages secure remote access, SSL termination, and traffic routing. This design consolidates personal, development, and production-style workloads into a single platform while maintaining strict security, reliability, and operational flexibility.


Lessons Learned & Operational Impact

Building and maintaining this infrastructure has provided deep, hands-on experience with enterprise hardware, virtualization, networking, and complex service integration. The development process involved navigating numerous challenges—from planning and troubleshooting to executing high-stakes changes with minimal downtime.

Key technical hurdles included migrating large RAID arrays without service interruption, recovering from failed or "foreign-state" drives, and implementing GPU passthrough for hardware-accelerated workloads. I also tackled intricate DNS and networking issues, configured secure remote access protocols, and integrated centralized authentication across disparate services. Every project required a careful balance of performance, reliability, and security while keeping future scalability in mind.

These experiences underscored the critical importance of rigorous documentation, testing changes in staging environments, proactive system monitoring, and robust backup strategies. As the environment continues to evolve with new technologies and requirements, it remains a dynamic platform for refining technical expertise and problem-solving skills.
