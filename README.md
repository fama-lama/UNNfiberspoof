# UNNfiberspoof


# 🇧🇳 UNN Brunei Fiber Bypass: The Complete Guide

This guide provides technical steps to bypass standard UNN-issued ONTs (like the Huawei HG8245H) using a GPON SFP stick. This is specifically tested for the **ODI DFP-34X-2C3** and **ODI DFP-34X-2IY3**.

---

## 🛠️ Prerequisites
* **SFP Stick:** Ensure you have an **ODI DFP-34X-2C3** or **2IY3** with an **SC-APC** (Green) connector.
* **Media Converter/Switch:** A device to host the SFP stick (Media converter or a managed switch with SFP+ ports).
* **Capable Router:** A router that supports **MAC Address Spoofing** and **VLAN Tagging** (e.g., pfSense, OPNsense, ASUSWRT, OpenWrt).

---

## 🛰️ Step 1: Data Extraction (The "Source" ONT)
Log into your current ISP-provided ONT (typically at `192.168.100.1`) and record the following values:

### A. Network Config (`Status > WAN Information`)
* **[VLAN_ID]**: Usually `10` (Internet).
* **[VLAN_PRIO]**: Usually `0`.
* **[WAN_MAC]**: The MAC address assigned to the Internet WAN profile. **Crucial for Step 3.**

### B. Identity Config (`Status > Device Information`)
* **[PROD_CLASS]**: Device Type (e.g., `HG8245H`).
* **[HW_VER]**: Hardware version string.
* **[SW_VER]**: Software version string.
* **[FULL_SN]**: The Serial Number (the 12+ character string found in brackets after `HWTC`).
* **[SHORT_SN]**: The Serial Number string **not** in brackets (the human-readable model name).

### C. Authentication (`System Tools > ONT Authentication`)
* **[PLOAM_PWD]**: The ASCII password used for ONT registration.

---

## ⚡ Step 2: Fiber Link Authentication (Getting to O5)
Log into the Web UI of your ODI stick (Default IP is usually `192.168.1.1`).

### 1. WAN Configuration
* **Enable VLAN**: Checked/Yes
* **VLAN ID**: Enter **[VLAN_ID]**
* **Priority**: Enter **[VLAN_PRIO]**
* **Channel Mode**: `Bridged`
* **Admin Status**: `Enabled`
* **Connection Type**: `Internet`
* **Port Mapping**: Enabled (Select the available port)

### 2. GPON Settings (`Admin > GPON Settings`)
Input the following values to synchronize with the UNN OLT. This mimics your old Huawei unit's identity:

| Field | Value to Input |
| :--- | :--- |
| **LOID / LOID Password** | *Leave Blank* |
| **PLOAM Format** | `ASCII` |
| **PLOAM Password** | **[PLOAM_PWD]** |
| **Serial Number** | **[FULL_SN]** |
| **OMCI Vendor ID** | `HWTC` |
| **OMCI Software Version 1** | **[SW_VER]** |
| **OMCI Software Version 2** | **[SW_VER]** |
| **OMCC Version** | `0x80` |
| **CWMP Product Class** | **[PROD_CLASS]** |
| **HW Version** | **[HW_VER]** |
| **Device Serial Number** | **[SHORT_SN]** |

> **Verification:** Navigate to the **Status > PON** page. If the **ONU State** shows **O5 (Operation)**, your stick has successfully authenticated with the UNN network.

---

## 🌐 Step 3: Router Setup & MAC Spoofing
Even with an O5 link, the ISP's DHCP server will often refuse to issue an IP address to a "new" device identity.

1. **Physical Connection**: Connect your SFP stick (via your converter/switch) to your router's **WAN port**.
2. **MAC Spoofing**: In your router's WAN settings, find the "MAC Address" or "Clone MAC" field and set it to match **[WAN_MAC]** recorded in Step 1.
3. **Connection Type**: Set to `DHCP` (IPv4).
4. **Apply Settings**: Your router should now receive a Public IP address immediately.

---

## ℹ️ Important Notes
* **VoIP**: Landline services (telephony) will **not** function with this bypass method. 
* **DHCP Leases**: If you do not spoof the MAC address, you may experience a "No IP" state for up to 4 hours while waiting for the UNN DHCP lease to reset.
* **Heat Management**: The **2C3** and **2IY3** models generate significant heat. Ensure your switch or media converter has adequate airflow to prevent thermal throttling or disconnects.
* **ODI webui access**: i set up ODI stick DHCP mode as none and use static ip. once the ODI becomes upstream of the router WAN, you will need to figure out firewall rules on your router to access it.
