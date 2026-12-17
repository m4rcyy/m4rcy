---
title: "RetailBreach Lab"
published: 2026-12-17
description: Investigate network traffic with Wireshark to identify attacker activity, investigate XSS and session compromise, and identify exploited web application vulnerabilities.
image: ../../../assets/images/header2.jpg
tags: [Network Forensics, Blue Team, Wireshark, XSS]
tactic: Reconnaissance, Initial Access, Execution, Credential Access, Discovery, Lateral Movement
tools: Wireshark, NetworkMiner
category: CyberDefender
draft: false
---

## Introduction

In this lab, I investigated a PCAP file to understand how an attacker targeted the ShopSphere web application. The investigation covers directory brute-forcing, Cross-Site Scripting (XSS), suspected session hijacking and Path Traversal.

I'm still learning network forensics, so I'll explain why I used each Wireshark filter and how I interpreted the results.

## Indicators of Compromise (IoCs)

| Indicator | Value | Description |
| --- | --- | --- |
| Attacker IP | `111.224.180.128` | Source of suspicious web requests |
| Web server IP | `73.124.17.52` | Targeted ShopSphere server |
| Domain | `shopsphere.com` | Targeted web application |
| Tool | Gobuster 3.6 | Directory enumeration tool observed in HTTP traffic |

The suspected administrator IP is `135.143.142.5`. It is included here as investigation context, not as a malicious indicator.

### Q1

> Identifying an attacker's IP address is crucial for mapping the attack's extent and planning an effective response. What is the attacker's IP address?

To find the IP address, I started by going to **Statistics → Conversations → IPv4** in Wireshark.

![IPv4 conversations](../../../assets/images/cyberd/retailbreach/1.png)

*Figure 1: IPv4 conversations showing the number of packets exchanged between hosts.*

Here, we can see two IP addresses communicating with the same destination IP, `73.124.17.52`.

| IP address | Packets |
| --- | ---: |
| `111.224.180.128` | 14,517 |
| `135.143.142.5` | 179 |

The first IP address stands out because it is associated with significantly more packets. This made it a good starting point for the investigation, although a high packet count alone does not prove that a host is malicious.

We can also use NetworkMiner to identify the hosts in the PCAP file.

![NetworkMiner hosts](../../../assets/images/cyberd/retailbreach/2.png)

*Figure 2: NetworkMiner showing the hosts identified in the PCAP file.*

NetworkMiner identifies `73.124.17.52` as the ShopSphere server, `135.143.142.5` as a Windows host and `111.224.180.128` as an unknown host. The suspicious HTTP activity identified in the following questions supports the identification of the attacker.

**Answer:**

```text
111.224.180.128
```

### Q2

> The attacker used a directory brute-forcing tool to discover hidden paths. Which tool did the attacker use to perform the brute-forcing?

:::important
Before continuing, change the time display format to UTC by going to **View → Time Display Format → UTC Date and Time of Day**.
:::

Directory brute-forcing involves sending numerous HTTP requests to discover directories and files on a web server. Since these tools commonly use GET requests, I started with this filter:

```text
http.request.method == "GET"
```

HTTP requests often contain a header called `User-Agent`, which identifies the client software sending the request. Automated tools sometimes include their name and version in this header.

Choose a packet from the attacker's IP address, expand **Hypertext Transfer Protocol**, right-click the User-Agent field and select **Apply as Column**.

![User-Agent column](../../../assets/images/cyberd/retailbreach/3.png)

*Figure 3: Adding the HTTP User-Agent field as a column in Wireshark.*

This makes it easier to compare User-Agent values without opening every packet individually. In the results, I identified Gobuster 3.6. The first occurrence I noted was packet 200, at 2024-03-29 12:01:40.

![Gobuster traffic](../../../assets/images/cyberd/retailbreach/4.png)

*Figure 4: User-Agent values identifying Gobuster as the suspected directory brute-forcing tool.*

A User-Agent can be modified, so it is useful to compare this finding with the repeated requests to different paths.

**Answer:**

```text
gobuster
```

### Q3

> Cross-Site Scripting (XSS) allows attackers to inject malicious scripts into web pages viewed by users. Can you specify the XSS payload that the attacker used to compromise the integrity of the web application?

XSS is a web application vulnerability that occurs when untrusted input is rendered as executable content in a user's browser.

Since the attacker may have submitted malicious input through a web form, I started by filtering HTTP POST requests. XSS is not limited to POST requests, but this was a useful starting point for this investigation.

```text
http.request.method == "POST"
```

![HTTP POST requests](../../../assets/images/cyberd/retailbreach/5.png)

*Figure 5: Filtered HTTP POST requests showing submissions to the ShopSphere web application.*

From the results, I identified two POST requests from the attacker's IP address: packets 10042 and 10058. Both were directed to `/reviews.php`.

I right-clicked each packet and selected **Follow → HTTP Stream** to examine the requests and their corresponding responses.

**Packet 10042 — 2024-03-29 12:07:37**

![Normal review](../../../assets/images/cyberd/retailbreach/7.png)

*Figure 6: HTTP stream associated with packet 10042, showing an ordinary customer review.*

The first stream shows a normal customer review containing the text "A great shop!". No malicious JavaScript was observed in the displayed review.

**Packet 10058 — 2024-03-29 12:08:47**

![Suspicious review](../../../assets/images/cyberd/retailbreach/6.png)

*Figure 7: HTTP stream associated with packet 10058, showing malicious JavaScript embedded in the review section.*

Unlike the previous response, this response contains malicious JavaScript within the customer review section. The script attempts to transmit browser-accessible cookies to a destination associated with the attacker.

:::note
This suggests Stored XSS, where malicious input persists in an application and can affect users who visit the page later. A subsequent response containing the same script would help confirm that the content persisted.
:::

**Answer:** 
![Suspicious review](../../../assets/images/cyberd/retailbreach/9.png)


### Q4

> Pinpointing the exact moment an admin user encounters the injected malicious script is crucial for understanding the timeline of a security breach. Can you provide the UTC timestamp when the admin user first visited the page containing the injected malicious script?

From Q3, we know that the malicious script appeared on `/reviews.php`. The suspected administrator's IP address is `135.143.142.5`.

I focused on requests to the review page that did not originate from the attacker, as suggested by the lab hint. This helped narrow down the traffic to other visitors.

![Review page visits](../../../assets/images/cyberd/retailbreach/8.png)

*Figure 8: Requests to the review page used to identify the administrator's visit after the injection.*

Since the malicious script was observed at 12:08:47, the relevant visit was packet 10106, at 12:09. A page visit establishes that the page was requested, but does not independently prove that the script executed.

**Answer:**

```text
2024-03-29 12:09
```

### Q5

> The theft of a session token through XSS is a serious security breach that allows unauthorized access. Can you provide the session token that the attacker acquired and used for this unauthorized access?

From Q4, we know that the administrator visited the affected page at packet 10106. I continued reviewing HTTP activity after this event to understand what happened next.

![Subsequent HTTP activity](../../../assets/images/cyberd/retailbreach/image.png)

*Figure 9: HTTP requests following the administrator's visit to the affected review page.*

A session cookie can contain an identifier that allows a web application to recognise an authenticated user. If this identifier is stolen, another person may be able to impersonate that user. This is known as session hijacking.

The captured activity includes requests to public pages followed by requests to administrative pages.

![Earlier HTTP stream](../../../assets/images/cyberd/retailbreach/image%201.png)

*Figure 10: Earlier HTTP activity associated with a session cookie.*

![Later HTTP stream](../../../assets/images/cyberd/retailbreach/image%202.png)

*Figure 11: Later HTTP activity associated with suspected session compromise.*

The transition to administrative requests is consistent with suspected session hijacking. However, requests alone do not prove that the server granted access or that the session belonged to the administrator. The corresponding responses would provide stronger evidence.

**Answer:** Session identifier redacted for publication.


### Q6

> Identifying which scripts have been exploited is crucial for mitigating vulnerabilities in a web application. What is the name of the script that was exploited by the attacker?

![Administrative requests](../../../assets/images/cyberd/retailbreach/image%203.png)

*Figure 12: HTTP requests showing suspicious activity within the administrative section of ShopSphere.*

From the filtered results, I noticed three interesting packets: 10196, 10205 and 10217.

| Packet | Requested resource | Observation |
| --- | --- | --- |
| 10196 | `/admin/log_viewer.php` | Access to the log viewer page |
| 10205 | Log viewer | Request for an ordinary application log |
| 10217 | Log viewer | Attempt to access a sensitive system file |

A log viewer allows administrators to read application logs through a web interface. The change from ordinary log access to suspicious file access suggests a Path Traversal vulnerability.

Path Traversal occurs when an application does not properly restrict user-supplied file paths to the intended directory.

Based on these findings, the targeted PHP script was `log_viewer.php`.

**Answer:**

```text
log_viewer.php
```

### Q7

> Exploiting vulnerabilities to access sensitive system files is a common tactic used by attackers. Can you identify the specific payload the attacker used to access a sensitive system file?

The same traffic from Q6 shows a suspected Path Traversal attempt in packet 10217. The request references a sensitive Linux system file outside the intended log directory.

The request demonstrates attempted file access. To confirm whether it succeeded, we would need to examine the corresponding server response for evidence of disclosure.

**Answer:** 
```text
../../../../../etc/passwd
```

## Attack Timeline

All times below are UTC on 2024-03-29, as recorded in the investigation notes.

| Time | Event |
| --- | --- |
| 12:01:40 | Gobuster activity observed |
| 12:07:37 | Normal customer review observed |
| 12:08:47 | Malicious JavaScript observed in the review page |
| 12:09 | Suspected administrator visits the affected page |
| 12:10–12:11 | Subsequent public and administrative page requests |
| 12:11–12:12 | Log viewer activity and suspected Path Traversal attempt |

## Conclusion

This lab helped me understand how different pieces of network evidence can be connected to reconstruct an attack timeline. Instead of looking at each packet individually, I learned to compare HTTP requests and responses, inspect HTTP headers and use timestamps to narrow down my investigation.

One important takeaway is that suspicious requests do not always mean an attack succeeded. Checking the corresponding responses is just as important when investigating a PCAP file.
