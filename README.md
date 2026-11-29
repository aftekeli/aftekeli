<picture>
  <source media="(max-width: 640px)" srcset="./network-security-cover-compact.svg">
  <img src="./network-security-cover.svg" width="100%" alt="Ahmet Faruk Tekeli — Computer Engineer, Network &amp; Security">
</picture>

I’m a computer engineering graduate working as a **Network & Security Engineer (Candidate) at SunExpress**. I support routing, firewall and VPN operations across multiple sites. When connectivity breaks, I follow the traffic through routing tables, firewall policy, packet captures and logs. After a change, I check that traffic is flowing and the service is reachable.

**[Portfolio](https://www.aftekeli.me/en)** · **[CV in English](https://www.aftekeli.me/cv/ahmet-faruk-tekeli-cv-en.pdf)** · **[Türkçe CV](https://www.aftekeli.me/cv/ahmet-faruk-tekeli-cv-tr.pdf)** · **[LinkedIn](https://www.linkedin.com/in/ahmetfaruktekeli/)**

## Selected engineering work

### LTE migration to FortiGate · SunExpress

I moved interface, routing, NAT/PAT, ACL and VPN configuration from Cisco LTE to FortiGate. After cutover I checked that FortiExtender had registered with the carrier and received an IP address, existing IPsec tunnels were back up, and traffic flowed as expected. [SunExpress experience](https://www.aftekeli.me/en#deneyim)

### Azure firewall recovery · SunExpress

When a primary FortiGate VM failed to start, I rebuilt it and corrected its version, HA and autoscale settings. During recovery, the team updated the load balancer and promoted the secondary firewall. We checked HA membership and configuration sync, ran a successful failover test, and confirmed traffic continued to flow after restoring the original roles. [SunExpress experience](https://www.aftekeli.me/en#deneyim)

### Public service, private deployment access · Personal project

I built a Next.js portfolio backed by a Dockerized Socket.IO service on Oracle Cloud. Nginx handles HTTPS and WebSocket traffic. I moved SSH management and GitHub Actions deployment to Tailscale, then verified that public SSH was unreachable, deployment succeeded, and the application still responded. [Architecture and verification](case-studies/portfolio-infrastructure.md) · [Live WebSocket demo](https://www.aftekeli.me/chat/demo)

## Software and engineering projects

- **Motor vibration monitoring** · An ESP32 course project that runs a TinyML model on-device and publishes telemetry to Arduino IoT Cloud. The public repository includes firmware, labeled recordings, an architecture diagram and a demo. [Project repository](https://github.com/aftekeli/CSE328-Term-Project)
- **Ragby** · During my computer engineering internship at SAN Tourism Software Group, I contributed to migrating vector storage from ChromaDB to PostgreSQL/pgvector, integrating JWT authentication and the web interface, and setting up the Docker environment. [Internship experience](https://www.aftekeli.me/en#deneyim)

## Technical focus

- **Enterprise networking and security** · Routing and switching, BGP, SD-WAN, IPsec VPN and firewall policies. I work with Cisco, Fortinet and Palo Alto platforms and help troubleshoot connectivity in AWS and Azure.
- **Hands-on lab** · I build GNS3 scenarios for VLANs, routing, redundancy and access control while preparing for the Cisco CCNA 200-301 exam.
- **Education** · BSc in Computer Engineering, Akdeniz University. I completed the degree in English. [Education and professional development](https://www.aftekeli.me/en#egitim)
