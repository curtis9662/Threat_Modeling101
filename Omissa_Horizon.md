
<img width="1819" height="975" alt="image" src="https://github.com/user-attachments/assets/f13e1c5f-4c9d-41a3-86fd-cabdbe94d3d8" />
<img width="682" height="348" alt="image" src="https://github.com/user-attachments/assets/b18c060a-6681-4237-a2df-62bb6a6debea" />
# Omnissa Horizon: Client Overview & Offsite Access Capabilities

**Omnissa Horizon** (formerly VMware Horizon) is a market-leading digital workspace platform that delivers virtual desktops and applications across on-premises, cloud, and hybrid environments. For modern organizations, ensuring seamless, high-performance, and secure offsite access for endpoint clients is paramount. 

This document provides a comprehensive overview of the Omnissa Horizon Client and its core capabilities regarding endpoint-to-client offsite application and network access.

---

## 1. Executive Summary

Omnissa Horizon modernizes end-user computing by decoupling the desktop operating system, applications, and user data from the physical endpoint hardware. Through centralized management, Horizon enables users to securely connect to complete virtual desktop infrastructures (VDI), published applications, or physical office PCs from any remote location without exposing internal networks to unmanaged device risks. By replacing traditional VPN architectures with edge-based secure proxying, Horizon delivers an uncompromising user experience over variable offsite network connections.

## 2. Core Architecture for Offsite Access

Delivering offsite access relies on a secure, multi-tier architecture that authenticates users at the network edge before brokering connections to internal resources.

*   **Omnissa Horizon Client:** The endpoint software application installed on user devices (Windows, macOS, Linux, iOS, Android, and ChromeOS). It establishes the protocol session connection. Alternatively, an **HTML5 Web Client** provides clientless access through modern web browsers.
*   **Unified Access Gateway (UAG):** A hardened, secure edge virtual appliance typically deployed in the DMZ. UAG acts as the secure gateway for external offsite connections, proxying authenticated traffic into the corporate network and eliminating the need for a traditional corporate VPN.
*   **Horizon Connection Server:** The central management component within the internal network that brokers client connections, integrates with Active Directory for authentication, enforces entitlement policies, and tracks user session states.
*   **Horizon Agent:** A lightweight service installed on the target machine (a virtual desktop, a Remote Desktop Session Host (RDSH) server, or a physical office PC). It communicates with the Connection Server to establish the display protocol session.

---

## 3. Network Access & Security Capabilities

Omnissa Horizon is purpose-built to handle untrusted remote networks and personal endpoints while maintaining strict corporate security boundaries.

### VPN-Less Secure Edge Access
Traditional VPNs grant endpoints broad network-level access, increasing the attack surface. Omnissa Horizon utilizes the **Unified Access Gateway (UAG)** to provide identity-based, zero-trust network access. Users only gain access to the specific applications or desktop interfaces they are entitled to, and network traffic is restricted to the display protocol. The endpoint device never joins the internal corporate network directly.

### Advanced Authentication Integration
Security starts at the endpoint. Horizon supports a wide array of enterprise-grade authentication frameworks to verify offsite users:
*   **Single Sign-On (SSO):** True SSO integration using SAML-based identity providers (e.g., Microsoft Entra ID, Okta).
*   **Multi-Factor Authentication (MFA):** Native support for RADIUS, RSA SecurID, and Smart Card (PIV/CAC) authentication at the edge.
*   **Contextual Access Policies:** Horizon evaluates device posture, network location, and user roles to dynamically adapt access privileges. Unmanaged external devices may be restricted from downloading files or accessing sensitive applications.

### Encrypted Traffic Flow
All external communication between the Horizon Client and the UAG is encapsulated within TLS-encrypted HTTPS tunnels. Once authenticated, the display protocol traffic (Blast Extreme or PCoIP) is securely proxied through the UAG's **Blast Secure Gateway**, ensuring that offsite traffic remains impenetrable to interception.

---

## 4. Application Access & Delivery

Horizon goes beyond full desktop virtualization by offering granular, offsite application delivery methods tailored to different use cases.

### Published Applications (RDSH)
For environments where users only need access to specific corporate applications (like an ERP system, heavy database client, or legacy Windows app) rather than a full Windows desktop, Horizon can broker access to Remote Desktop Session Host (RDSH) servers. The application window appears on the remote endpoint seamlessly, looking and behaving like a locally installed app.

### Omnissa App Volumes
Omnissa App Volumes provides real-time application delivery and lifecycle management. Applications are packaged into read-only virtual disks and instantly attached to user sessions at login. This ensures offsite users have immediate access to their specific applications without IT having to maintain bloated, monolithic desktop images.

### Brokering to Physical Office PCs
In scenarios where power users require the dedicated compute resources of their physical office workstation (e.g., CAD designers, video editors), Horizon can broker remote connections directly to the physical Windows PC. The Horizon Agent is installed on the office PC, and the offsite user connects through the UAG, gaining the same secure, high-performance protocol experience without utilizing a VPN.

---

## 5. Endpoint Capabilities & User Experience

Maintaining a high-quality user experience is critical when delivering remote applications across variable internet connections.

### Blast Extreme Display Protocol
Omnissa’s proprietary **Blast Extreme** protocol dynamically adapts to changing offsite network conditions (latency, packet loss, bandwidth limitations). 
*   **TCP and UDP Support:** Blast utilizes UDP for high-performance graphics and video, while falling back to TCP when network conditions dictate.
*   **High-Definition Codecs:** It leverages advanced codecs like H.264, HEVC (H.265), and the Blast Codec to optimize screen encoding, drastically reducing bandwidth consumption while delivering pristine text and 4K multi-monitor graphics.

### Unified Communications Optimization
Running communication tools (Microsoft Teams, Zoom, Cisco Webex) inside a remote desktop traditionally causes severe audio/video lag ("hairpinning"). Horizon Client solves this via **Media Optimization**. Audio and video streams are offloaded and processed locally on the endpoint client, establishing peer-to-peer connections over the internet while keeping the application control interface within the secure virtual desktop.

### Comprehensive Peripheral Control
Administrators maintain strict, granular control over how the offsite endpoint interacts with the virtual environment:
*   **USB Redirection:** Can be blocked entirely, or restricted to specific device classes (e.g., allowing dictation microphones but blocking mass storage devices to prevent data exfiltration).
*   **Local Printing and Scanning:** Seamless mapping of home-office printers to the virtual desktop, managed by centralized policies.
*   **Client Drive Redirection:** Controlled file sharing between the user's local offsite endpoint and the virtual workspace.

---

## 6. Conclusion

Omnissa Horizon provides a robust, resilient, and highly secure framework for endpoint-to-client offsite access. By combining the resilient Blast Extreme display protocol with the hardened edge security of the Unified Access Gateway, organizations can confidently deliver corporate applications, data, and desktops to any device, on any network, without compromising the corporate security posture.
