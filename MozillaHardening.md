# Securing Mozilla Firefox in Kali Linux (Without Breaking Websites)

To secure Firefox in Kali Linux while ensuring websites continue to display and function as intended, you need a balance between strict privacy settings and functional web compatibility.

## 1. System Updates
Always ensure you are running the latest version of Firefox ESR (Extended Support Release) provided by Kali.
`sudo apt update && sudo apt install firefox-esr`

## 2. Enable HTTPS-Only Mode
Forces all connections to use encryption, protecting your data in transit.
1. Open Firefox Menu ☰ > **Settings**.
2. Go to **Privacy & Security**.
3. Scroll down to **HTTPS-Only Mode**.
4. Select **Enable HTTPS-Only Mode in all windows**.

## 3. Enhanced Tracking Protection (ETP)
Block known trackers without completely disabling JavaScript (which breaks most modern sites).
1. Go to **Settings** > **Privacy & Security**.
2. Under **Enhanced Tracking Protection**, select **Strict**.
*Fixing Broken Sites:* If a website fails to load correctly, click the **Shield Icon** next to the URL and toggle the switch to off for that specific site. This whitelists the site while keeping you secure elsewhere.

## 4. Secure DNS (DNS over HTTPS)
Prevents your ISP or local network from seeing your DNS requests.
1. Go to **Settings** > **Privacy & Security**.
2. Scroll to **DNS over HTTPS**.
3. Select **Increased Protection** and choose **Cloudflare** or **NextDNS**.

## 5. Install Minimal, High-Impact Extensions
Avoid installing too many extensions as they increase your browser fingerprint. Stick to these to secure your browsing without breaking rendering:
*   **uBlock Origin:** The most efficient ad and tracker blocker. Leave it on default settings—it is designed to block malicious scripts and trackers while allowing cosmetic page elements to load properly.
*   **ClearURLs:** Automatically removes tracking elements from URLs without affecting the destination.

*(Note: Avoid NoScript or uMatrix if your primary goal includes ensuring websites display as intended out-of-the-box, as they require constant manual configuration).*

## 6. Disable Telemetry
Prevent Firefox from sending usage data to Mozilla.
1. Go to **Settings** > **Privacy & Security**.
2. Scroll to **Firefox Data Collection and Use**.
3. Uncheck all boxes in this section.

## 7. Hardening via `about:config` (Safe Tweaks)
Type `about:config` in your URL bar, accept the risk, and modify the following settings:
*   `media.peerconnection.enabled` -> **false** (Prevents WebRTC from leaking your real IP address when using a VPN. *Re-enable this only if you need to use browser-based video conferencing*).
*   `privacy.firstparty.isolate` -> **true** (Forces cookies to be isolated to the domain that created them, preventing cross-site tracking without breaking site logins).
