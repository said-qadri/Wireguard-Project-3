# Wireguard-Project-3

# WireGuard VPN Deployment Using Docker (Project 3)

**Student Name:** Said Qadri  
**Course:** CYB-3533 – System Administration  
**Project Type:** Cloud-Based VPN Deployment  

---

## Project Overview

This project involved deploying a secure Virtual Private Network (VPN) using WireGuard in a cloud-hosted Linux environment. The VPN server was deployed inside a Docker container to simplify configuration and improve portability. A mobile device was configured as a VPN client, and the tunnel was verified by checking that the client’s public IP address changed when the VPN was enabled. This project demonstrates practical skills in system administration, containerization, and secure networking.

---

## System Architecture

The VPN architecture consisted of a single WireGuard server running on a DigitalOcean Ubuntu droplet and one mobile client acting as a VPN peer. The server handled encryption, peer authentication, and traffic routing. All VPN traffic from the client was tunneled securely through the cloud server before reaching the public internet.

---

## Cloud Server Setup

A DigitalOcean droplet was created using Ubuntu 24.04 LTS. The server was provisioned with one virtual CPU, 1 GB of RAM, and sufficient disk storage to support Docker and WireGuard services. Once the droplet was active, SSH was used to remotely access the server and perform all administrative tasks. The public IPv4 address assigned to the droplet was later configured as the WireGuard server endpoint.

---

## Docker and Docker Compose Installation

Docker Engine and Docker Compose were installed on the Ubuntu server to enable containerized application deployment. After installation, the Docker service was started and verified. Docker Compose was also tested to ensure it could successfully manage service definitions and container lifecycles. Using Docker eliminated the need to manually install WireGuard directly on the host operating system.

---

## WireGuard Container Configuration

The WireGuard VPN was deployed using the LinuxServer WireGuard Docker image. A `docker-compose.yml` file was created to define the service configuration. Key parameters included:

- Server public IP address  
- UDP port 51820 for VPN traffic  
- Time zone configuration  
- User and group permissions  
- Automatic generation of VPN peers  

A persistent configuration directory was mounted into the container to ensure that cryptographic keys and peer configurations remained available even if the container was restarted or updated.

---

## Service Deployment and Startup

After completing the Docker Compose configuration, the WireGuard service was launched in detached mode. During startup, the container initialized the WireGuard interface and applied the configured networking rules. A container status check confirmed that the VPN service was running and listening for incoming UDP connections.

---

## VPN Peer Configuration

When the WireGuard container started for the first time, it automatically generated configuration files for each VPN peer. These files contained private and public keys, internal VPN IP addresses, and server connection details. The peer configurations were reviewed to ensure the correct endpoint address and port were specified before being used by client devices.

---

## Secure Configuration Transfer

To configure a mobile device, the peer configuration file was securely transferred from the cloud server to a local system using SCP. After correcting a directory path issue, the file was successfully copied. This configuration file could then be imported directly into the WireGuard mobile application or converted into a QR code for faster setup.

---

## Mobile Client Integration

The WireGuard mobile application was installed on a smartphone to act as a VPN client. The peer configuration was imported using a QR code generated on the server, which automatically populated all required fields. Once the VPN tunnel was enabled, all outgoing traffic from the mobile device was encrypted and routed through the WireGuard server.

---

## VPN Verification and Testing

To verify the VPN tunnel, a public IP address lookup was performed while the VPN connection was active. The reported IP address matched the DigitalOcean server’s public IP instead of the local network or cellular provider. This confirmed that traffic was successfully being routed through the WireGuard VPN tunnel.

---

## Log Inspection and Validation

Additional validation was performed by reviewing the WireGuard container logs and configuration directories. The logs showed successful interface initialization, peer handshakes, and encrypted data transfer events. These logs confirmed that the VPN tunnel was stable and operating as expected.

---

## Troubleshooting and Challenges

Several challenges were encountered during the lab, including locating configuration directories within the container and resolving file path errors when transferring peer configuration files. These issues were resolved through directory inspection and careful command execution. Addressing these challenges improved understanding of container file systems and VPN configuration workflows.

---

## Conclusion

This project successfully demonstrated the deployment of a secure, containerized WireGuard VPN in a cloud environment. A mobile client was connected to the VPN, encrypted communication was verified, and server logs confirmed stable operation. The project provided valuable hands-on experience with Docker, cloud infrastructure, VPN technologies, and Linux system administration.

---
