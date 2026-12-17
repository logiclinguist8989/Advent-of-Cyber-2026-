# Day 15: Who Turned Out the Lights?

**Advent of Cyber 2026 – TryHackMe**

![TryHackMe](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber-red?logo=tryhackme)
![Topic](https://img.shields.io/badge/Topic-Network%20Traffic%20Analysis-blue)
![Tool](https://img.shields.io/badge/Tool-Wireshark-purple)

## Room Overview

| Detail | Information |
|---|---|
| Challenge | Who Turned Out the Lights? |
| Event | Advent of Cyber 2026 – Day 15 |
| Room Code | `networktrafficanalysis-aoc2026-f9nsphgbrg` |
| Primary Tool | Wireshark |
| Main Topics | Network Traffic Analysis, HTTP, PCAP, Packet Inspection |

### Learning Objectives

By completing this challenge, I learned how to:

- Understand fundamental network traffic concepts.
- Identify source and destination IP addresses in captured packets.
- Analyse network traffic using Wireshark.
- Apply display filters to isolate HTTP communication.
- Follow HTTP streams to reconstruct client-server conversations.
- Inspect HTTP headers and identify exposed authentication credentials.
- Recognize suspicious User-Agent values and unusual HTTP requests.
- Investigate network activity using packet-capture evidence.

---

## Task 2: What Is Network Traffic?

Network traffic refers to the data exchanged between devices over a network. Every communication involves information that helps devices identify where data comes from, where it is going, and how it should be interpreted.

### Core Network Traffic Concepts

| Concept | Explanation |
|---|---|
| Packet | A formatted unit of data transmitted across a network. |
| IP Address | A logical network address used to identify the source and destination of IP communication. |
| Protocol | A set of communication rules that defines how devices exchange data. |
| PCAP | A packet-capture recording containing network traffic collected over a period of time. |

### Common Network Protocols

**HTTP (Hypertext Transfer Protocol)**

Used for communication between web clients and web servers. It carries requests, responses, headers, and application data.

**DNS (Domain Name System)**

Translates domain names, such as `vaulthaxors.thm`, into IP addresses so devices can locate network services.

**TCP (Transmission Control Protocol)**

Provides reliable, ordered data delivery between applications communicating over an IP network.

### Understanding Packet Captures

A packet capture records network packets as they are observed by a capture interface. Security analysts use these recordings to investigate suspicious communication, identify unusual connections, and reconstruct network activity.

A PCAP file can therefore provide valuable evidence during incident investigation.

### Task 2 – Answers

| Question | Answer |
|---|---|
| What do we call a single envelope of data sent across a network? | `packet` |
| What information acts like the from and to address on that envelope? | `IP address` |
| What is the name for a saved recording of network traffic? | `PCAP` |

---

## Task 3: Getting Started With Wireshark

**Wireshark** is a network protocol analyser that allows analysts to capture and inspect packets exchanged across a network.

It is widely used for network troubleshooting, protocol analysis, security monitoring, and incident investigation.

### Understanding the Wireshark Interface

The Wireshark interface contains three primary analysis panes:

| Pane | Purpose |
|---|---|
| Packet List | Displays captured packets with information such as packet number, time, source, destination, protocol, and summary. |
| Packet Details | Displays the protocol layers and fields of the selected packet. |
| Packet Bytes | Displays the raw packet data in hexadecimal and ASCII formats. |

### Practical Analysis: `training.pcapng`

The following steps demonstrate the basic workflow used during the investigation.

#### Step 1: Open the Capture File

Navigate to the provided artefacts directory and open:

```text
training.pcapng
```

Load the file in Wireshark to begin packet analysis.

#### Step 2: Filter HTTP Traffic

Enter the following display filter:

```wireshark
http
```

Press Enter to display HTTP packets.

Display filters help reduce unnecessary traffic and make it easier to focus on a particular protocol.

#### Step 3: Follow an HTTP Stream

1. Select an HTTP request in the packet list.
2. Right-click the selected packet.
3. Choose **Follow → HTTP Stream**.
4. Inspect the reconstructed client-server conversation.

Following the stream revealed the page title:

```html
<title>welcome</title>
```

This technique is useful for understanding the complete HTTP conversation instead of analysing individual packets separately.

#### Step 4: Inspect HTTP Authorization Headers

Use the following display filter:

```wireshark
http.request.uri == "/login"
```

Select the accepted login request and expand:

**Hypertext Transfer Protocol → Authorization**

Wireshark displays the decoded credentials from the Base64-encoded HTTP Basic Authentication header:

```text
townhall:gingerbread
```

**Security observation:** Base64 is an encoding mechanism, not encryption. HTTP Basic Authentication credentials can be exposed if transmitted without appropriate transport protection, such as HTTPS with properly configured TLS.

### Task 3 – Answers

| Question | Answer |
|---|---|
| Which display filter shows only web traffic? | `http` |
| Which packet-list column identifies the computer a packet was sent to? | `Destination` |
| What single word appears in the page title when following the HTTP stream? | `welcome` |
| What credentials does the accepted staff login request use? | `townhall:gingerbread` |

---

## Task 4: Practical – Catching the GET Bandits

This task involves investigating the `blackout.pcapng` capture to identify suspicious HTTP activity associated with the Wareville power-grid incident.

The objective is to identify the attacker's HTTP signature, locate the administrative request, inspect authentication information, and recover the challenge flag.

### Step 1: Open the Blackout Capture

Open the provided file:

```text
blackout.pcapng
```

Load it into Wireshark for analysis.

### Step 2: Filter HTTP Traffic

Apply the following display filter:

```wireshark
http
```

Review the packet list and focus on unusual HTTP requests.

### Step 3: Identify the Attacker's User-Agent

Inspect HTTP request headers and identify the distinctive User-Agent value:

```http
User-Agent: GET-Bandits/1.0
```

The User-Agent provides an investigation lead that helps distinguish the suspicious requests from other HTTP activity in the capture.

However, User-Agent values can be manually modified, so they should not be treated as proof of an attacker's identity.

### Step 4: Locate the Administrative Request

Identify requests targeting the following endpoint:

```text
/admin/blackout
```

This endpoint is associated with the power-grid administrative action investigated in the challenge.

### Step 5: Inspect the Authorization Header

Expand the HTTP Authorization header in the packet details pane.

The decoded credentials are:

```text
gridops:black0ut
```

This demonstrates why authentication information transmitted through unprotected HTTP communication can become visible in packet captures.

### Step 6: Follow the HTTP Streams

Follow the relevant HTTP streams to reconstruct the requests and responses exchanged between the client and server.

During the investigation, the stream data reveals the challenge flag:

```text
THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}
```

### Task 4 – Answers

| Question | Answer |
|---|---|
| What User-Agent is the attacker using? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials were used to log into the Wareville Power Grid admin page? | `gridops:black0ut` |
| What flag was discovered by following the streams? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## Task 5: Conclusion

This challenge demonstrated how packet-capture analysis can help security analysts investigate suspicious network activity.

By working with the provided PCAP files, I practised filtering HTTP traffic, examining packet details, reconstructing communication through HTTP streams, and identifying exposed authentication information.

### Key Technical Takeaways

1. **Packet analysis:** Network packets contain useful information about communication between devices.
2. **Display filtering:** Wireshark filters help isolate relevant traffic and reduce analysis noise.
3. **Stream reconstruction:** Following HTTP streams provides a clearer view of complete client-server conversations.
4. **HTTP header inspection:** Request headers can reveal useful investigation details, including User-Agent and Authorization values.
5. **Credential exposure:** Base64-encoded credentials are not encrypted and can be recovered from unprotected HTTP traffic.
6. **Evidence-based investigation:** Packet captures provide technical evidence that helps analysts understand suspicious activity.

### Defensive Recommendations

| Security Area | Recommended Practice |
|---|---|
| Web Communication | Use HTTPS with properly configured TLS. |
| Authentication | Avoid transmitting credentials through unencrypted HTTP. |
| Network Monitoring | Monitor unusual HTTP requests and suspicious connection patterns. |
| Traffic Analysis | Retain relevant packet captures for investigation and troubleshooting. |
| Access Control | Restrict access to administrative endpoints and enforce strong authentication. |
| Incident Response | Correlate packet evidence with server, endpoint, and authentication logs before drawing conclusions. |

### Further Learning

The following topics and tools are useful for developing network traffic analysis skills:

- **Traffic Analysis Essentials:** Further practice with network traffic investigation.
- **TShark:** Command-line packet analysis tool included with Wireshark.
- **Wireshark Display Filters:** Advanced filtering and protocol inspection.
- **TCP/IP Fundamentals:** Understanding packet delivery, transport, and network communication.

## Conclusion

Day 15, **Who Turned Out the Lights?**, strengthened my understanding of network traffic analysis and demonstrated how Wireshark can be used during a security investigation.

The challenge reinforced an important principle of cybersecurity: network communication leaves observable traces, and analysing those traces can reveal suspicious activity, exposed credentials, and potentially compromised services.

**Challenge Status:** Completed

**Flag:** `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`

---

*Disclaimer: This write-up documents activities performed in the authorized TryHackMe Advent of Cyber 2026 training environment using the provided packet captures and lab resources.*
