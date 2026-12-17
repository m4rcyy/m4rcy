---
title: "XXE Infiltration Lab"
published: 2026-12-16
description: Analyze PCAP data using Wireshark to identify XXE vulnerabilities, investigate credential exposure, and detect web shell uploads for persistence.
image: ../../../assets/images/header2.jpg
tags: [Blue Team, Wireshark, Network Forensics, XXE]
tactic: Impact
tools: Wireshark
category: CyberDefender
draft: false
---

## Introduction

XXE stands for XML External Entity Injection. It occurs when an application processes XML input using an insecure XML parser that allows external entities to be resolved.

In this lab, we'll use Wireshark to investigate a PCAP file and piece together the attacker's activities, from the initial port scan to the suspected web shell activity.

## Q1 — Identify the highest open TCP port

> During the attacker's port scan, what is the highest-numbered TCP port that responded as open on the victim host? (Hint: in a SYN scan, the victim's SYN-ACK source port is the open port.)

After starting the machine, we were given two folders: **Artifacts**, which contains the PCAP evidence, and **Tools**, which contains the tools we'll be using throughout the lab.

![Artifacts and Tools folders](../../../assets/images/cyberd/xxe/1.png)

*Figure 1: The Artifacts and Tools folders provided for the investigation.*

As mentioned in the hint, we'll focus on SYN-ACK packets. During a SYN scan, the attacker sends TCP SYN packets to different ports on the victim's host. The responses help us determine the state of each port.

| Response | Meaning |
| --- | --- |
| SYN-ACK | Port is open |
| RST-ACK | Port is closed |
| No response | Port may be filtered |

Apply the following display filter:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

This shows packets that have both the SYN and ACK flags set.

Look at the **Info** column in Wireshark. The black arrow in the figure points to the source port, while the red arrow points to the destination port.

![Source and destination TCP ports](../../../assets/images/cyberd/xxe/3.png)

*Figure 2: Identifying the source and destination ports in a SYN-ACK packet.*

:::note
For a SYN-ACK sent by the victim in response to a scan, the source port is the port that responded as open. The destination port belongs to the client that initiated the connection.
:::

After reviewing the victim's responses during the scan, the highest open port I found was **3306**.

![Highest open TCP port](../../../assets/images/cyberd/xxe/2.png)

*Figure 3: Port 3306 identified among the victim's SYN-ACK responses.*

**Answer:**

```text
3306
```

## Q2 — Identify the vulnerable PHP script

> By identifying the vulnerable PHP script, security teams can directly address and mitigate the vulnerability. What's the complete URI of the PHP script vulnerable to XXE Injection?

Since we're investigating a web application vulnerability, we'll focus on HTTP traffic. XXE involves XML input being processed by an application, and POST requests commonly carry submitted data in their request body. This makes them a useful starting point.

Apply the following filter:

```text
http.request.method == "POST"
```

![Filtered HTTP POST requests](../../../assets/images/cyberd/xxe/4.png)

*Figure 4: HTTP POST requests displayed in Wireshark.*

From here, we can see packets labelled HTTP/XML in the Protocol column. Select a relevant packet and expand the **Hypertext Transfer Protocol** section in the packet details pane.

![HTTP request details](../../../assets/images/cyberd/xxe/5.png)

*Figure 5: The HTTP request details show the PHP script receiving the request.*

The Request URI points to `/review/upload.php`. This is the script associated with the suspicious XML uploads.

**Answer (request URI):**

```text
/review/upload.php
```

## Q3 — Identify the first malicious XML upload

> To construct the attack timeline and determine the initial point of compromise. What's the name of the first malicious XML file uploaded by the attacker?

Let's go back to the packet we inspected in Q2. Right-click it and select **Follow > TCP Stream** to view the conversation.

A single HTTP request or response may be split across multiple TCP packets. Following the TCP stream makes it easier to read the reconstructed conversation between the client and server instead of inspecting each packet individually.

![Malicious XML file upload](../../../assets/images/cyberd/xxe/6.png)

*Figure 6: The upload request shows the filename of the first suspicious XML document.*

The `filename` field in the Content-Disposition header shows the name of the uploaded XML file.

**Answer:**

```text
TheGreatGatsby.xml
```

## Q4 — Identify the exposed configuration file

> Understanding which sensitive files were accessed helps evaluate the breach's potential impact. What's the name of the web app configuration file the attacker read?

Continuing with the HTTP traffic from the previous questions, I reviewed the suspicious XML requests in chronological order and documented the resources referenced in each request.

The files the attacker uploaded are different from the resources referenced inside the XML. The following table summarises the findings.

| Uploaded XML file | Referenced resource |
| --- | --- |
| TheGreatGatsby.xml | `/etc/passwd` |
| 1984.xml | `index.php` |
| ToKillaMockingbird.xml | `config.php` |
| PrideandPrejudice.xml | External resource named `booking.php` |

While reviewing the traffic, I found that packet **88336** referenced the web application's configuration file.

![Configuration file access attempt](../../../assets/images/cyberd/xxe/7.png)

*Figure 7: Packet 88336 contains a reference to the application's configuration file.*

:::note
A file reference in an XML request shows attempted access. The corresponding response is needed to establish whether the file contents were actually disclosed.
:::

**Answer:**

```text
config.php
```

## Q5 — Investigate database credential exposure

> To assess the scope of the breach, what is the password for the compromised database user?

This question is related to Q4. Application configuration files often contain database connection settings, including a database name, username and password.

The captured conversation associated with the configuration file includes database connection information. This indicates that sensitive configuration data was exposed.

The configuration contains fields for the database host, database name, database username and password.

**Answer:**

```text
[REDACTED]
```

:::warning
The password has been redacted from this public write-up. In a real incident, exposed credentials should be treated as compromised and rotated.
:::

## Q6 — Identify the first subsequent MySQL connection

> After the configuration file was exposed, what is the timestamp (UTC) of the attacker's first subsequent MySQL connection? Use the Wireshark filter mysql.login_request to locate the handshake packet.

For this question, we're moving from HTTP to MySQL traffic.

Apply the filter provided in the question:

```text
mysql.login_request
```

This displays MySQL login requests, which are authentication attempts made by a client to a database server.

To view absolute timestamps in UTC, select **View > Time Display Format > UTC Date and Time of Day**.

![MySQL login requests](../../../assets/images/cyberd/xxe/8.png)

*Figure 8: MySQL login requests displayed in chronological order after applying the filter.*

There are several login requests in the results. However, the question asks for the first one after the configuration file exposure, not the first one in the entire capture.

Based on the packet numbers and timestamps, packet **88348** is the first subsequent MySQL login request, at 12:08:49.165156 UTC.

:::note
A MySQL login request shows an authentication attempt. It does not, by itself, prove that the login succeeded.
:::

**Answer (minute precision):**

```text
2024-05-31 12:08
```

## Q7 — Identify the web shell

> To eliminate the threat and prevent further unauthorized access, can you identify the name of the web shell that the attacker uploaded for remote code execution and persistence?

A web shell is a server-side script that can allow an attacker to remotely interact with a compromised web server.

During the later stages of the investigation, I found suspicious activity associated with `booking.php`.

![Suspicious web shell activity](../../../assets/images/cyberd/xxe/8.png)

*Figure 9: Captured HTTP traffic associated with booking.php shows an attempt to perform an unauthorized system operation.*

The captured request indicates an attempt to create a new system user through the suspicious PHP script, suggesting an attempt to establish persistence.

**Answer:**

```text
booking.php
```

## Conclusion

This lab helped me understand how different network protocols can be used to reconstruct an attack timeline. By reviewing the captured TCP, HTTP and MySQL traffic, I was able to identify the initial scanning activity, suspicious XML uploads, configuration file exposure, subsequent database login attempts and suspected web shell activity.

One of my main takeaways is that sending a request and successfully carrying out an attack are two different things. It's important to examine the corresponding responses and correlate events before drawing conclusions.
