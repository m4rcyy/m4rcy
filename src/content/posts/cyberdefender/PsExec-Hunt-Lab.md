---
title: PsExec Hunt Lab
published: 2026-12-17
description: Investigating PsExec lateral movement using Wireshark.
tags: [Wireshark, SMB, DFIR, CyberDefenders]
category: CyberDefenders
draft: false
---

## Scenario

An alert from the Intrusion Detection System (IDS) flagged suspicious lateral movement activity involving PsExec. This indicates potential unauthorized access and movement across the network. As a SOC Analyst, your task is to investigate the provided PCAP file to trace the attacker’s activities. Identify their entry point, the machines targeted, the extent of the breach, and any critical indicators that reveal their tactics and objectives within the compromised environment.

## Introduction

For this lab, I'll be analysing SMB traffic in Wireshark to identify the machines involved, the account used for authentication, and evidence of PsExec activity.

### What is PsExec?

PsExec is a legitimate Microsoft Sysinternals tool used to run processes remotely on Windows machines. However, attackers can also misuse it for lateral movement, which means moving from one machine to another within a network.

There are a few protocols worth understanding before starting the investigation:

| Protocol | Purpose |
| --- | --- |
| TCP | Establishes connections between machines |
| SMB2 | Provides access to shared resources, commonly over TCP port 445 |
| NTLMSSP | Carries NTLM authentication messages |
| DCERPC | Allows machines to request remote operations; it can also be carried over SMB |
| DNS / NBNS | Can help associate machine names with IP addresses |

## Q1 — Initial machine

> To effectively trace the attacker's activities within our network, can you identify the IP address of the machine from which the attacker initially gained access?

To find the IP address, I started by going to **Statistics → Conversations → IPv4** in Wireshark.

![IPv4 conversations](../../../assets/images/cyberd/PsExec/1.png)

*Figure 1: IPv4 conversations showing the number of packets exchanged between hosts.*

Here, we can see 10 IP addresses communicating. The IP address `10.0.0.130` stands out because it is associated with significantly more packets (38,284).

However, having the highest number of packets does not necessarily mean that the machine was compromised. It could simply be a heavily used server. Since the IDS alert mentions PsExec, I narrowed down the traffic to SMB:

```text
ip.addr == 10.0.0.130 && tcp.port == 445
```

To identify which machines initiated the connections, I used the following filter:

```text
tcp.dstport == 445 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

| Filter | Meaning |
| --- | --- |
| `tcp.dstport == 445` | Traffic destined for SMB port 445 |
| `tcp.flags.syn == 1` | Initial TCP connection request |
| `tcp.flags.ack == 0` | Excludes SYN-ACK responses |
| `&&` | All conditions must be true |

Before two machines communicate over TCP, they establish a connection using the three-way handshake: SYN, SYN-ACK and ACK. Here, we are only interested in the initial SYN because it tells us which machine initiated the connection.

![SMB connection attempts](../../../assets/images/cyberd/PsExec/2.png)

*Figure 2: Initial TCP SYN packets destined for SMB port 445.*

From the results, we can see that `10.0.0.130` initiated connections to `10.0.0.133` at 07:42:08 UTC and later to `10.0.0.131` at 07:46:19 UTC.

:::note
The SYN packets identify the connection initiator, not how the machine was originally compromised. The subsequent SMB activity helps support our conclusion.
:::

**Answer: `10.0.0.130`**

## Q2 — First target hostname

> To fully understand the extent of the breach, can you determine the machine's hostname to which the attacker first pivoted?

From Q1, we identified the following:

| Machine | IP address |
| --- | --- |
| Suspected attacker machine | `10.0.0.130` |
| First destination | `10.0.0.133` |
| Second destination | `10.0.0.131` |

Since `10.0.0.133` was contacted first, I started by finding its hostname. I applied the following filter:

```text
ip.addr == 10.0.0.133 && smb2
```

This filter is still quite broad because there are a lot of SMB operations. Here are a few of them:

![SMB operations](../../../assets/images/cyberd/PsExec/3.png)

*Figure 3: SMB2 traffic involving the first destination.*

| Info column | Purpose |
| --- | --- |
| Negotiate Protocol | Establishes the SMB version and capabilities |
| Session Setup | Handles authentication |
| Tree Connect | Connects to a network share |
| Ioctl | Performs control operations |
| Create Request | Opens or creates a file or resource |
| Close Request | Closes an opened resource |

For this question, I focused on Session Setup because NTLM authentication messages may contain information about the target machine.

| NTLM message type | Meaning |
| --- | --- |
| 1 | Negotiate |
| 2 | Challenge |
| 3 | Authenticate |

I narrowed the results to challenge messages sent by the first destination:

```text
ip.src == 10.0.0.133 && ntlmssp.messagetype == 2
```

![NTLM target name](../../../assets/images/cyberd/PsExec/4.png)

*Figure 4: NTLM challenge response revealing the target name.*

In packet 131, I expanded the SMB2 Session Setup Response and the NTLM Secure Service Provider section. The Target Name field shows `SALES-PC`.

:::tip
DNS (`dns`) and NetBIOS name resolution (`nbns`) can also help identify hostnames if the relevant records are present. In this case, the NTLM challenge provided the name directly.
:::

**Answer: `SALES-PC`**

## Q3 — Username used for authentication

> Knowing the username of the account the attacker used for authentication will give us insights into the extent of the breach. What is the username utilized by the attacker for authentication?

For Q2, I looked at the NTLM challenge. This time, I focused on the authentication message instead. The broader `ntlmssp` filter displays NTLM traffic, but I narrowed it down to the authentication messages exchanged between the two machines.

```text
ip.src == 10.0.0.130 && ip.dst == 10.0.0.133 && ntlmssp.messagetype == 3
```

The results showed different username values, including `ssales`, `IEUser` and `NULL`. At first, I was a bit confused about which account was relevant because some messages were labelled SMB2 and others DCERPC.

SMB2 provides access to remote resources, while DCERPC allows a machine to request remote operations. Both can have authentication contexts, so the usernames do not necessarily refer to the same operation.

Packet 132 contains the initial SMB authentication message with the username `ssales` and hostname `HR-PC`. The later SMB session information also associates `ssales` with the administrative share activity.

The following filter isolates the corresponding session setup response for checking the authentication status:

```text
frame.number == 133
```

:::note
A username appearing in an authentication request does not by itself prove that authentication succeeded. Check the server response and subsequent activity. A NULL username is not necessarily an account named NULL.
:::

**Answer: `ssales`**

## Q4 — Service executable

> After figuring out how the attacker moved within our network, we need to know what they did on the target machine. What's the name of the service executable the attacker set up on the target?

Since the question asks for an executable, I used **Ctrl + F** in Wireshark and selected Packet details, String, then searched for `.exe`.

The results included `PSEXESVC.exe` in packets 144 and 145, as well as later traffic such as packet 192. To focus on the initial request and response, I used:

```text
frame.number == 144 || frame.number == 145
```

The `||` operator means OR, so the filter displays either of these two packets.

![PsExec executable details](../../../assets/images/cyberd/PsExec/image.png)

*Figure 5: SMB2 packet details associated with PSEXESVC.exe.*

The filename is `PSEXESVC.exe`, a service executable associated with PsExec. The file disposition shown in the investigation is Overwrite If, which means the request is to overwrite the file if it exists or create it otherwise.

This finding supports the IDS alert, although a file creation request alone does not prove that the service was successfully installed or executed.

**Answer: `PSEXESVC.exe`**

## Q5 — Network share associated with the executable

> We need to know how the attacker installed the service on the compromised machine to understand the attacker's lateral movement tactics. This can help identify other affected systems. Which network share was used by PsExec to install the service on the target machine?

From Q4, we already know the filename. Now we need to identify the network share associated with it.

I went back to the SMB Tree Connect traffic. A Tree Connect request identifies the share being accessed, while a Tree ID associates subsequent SMB operations with that share.

```text
frame.number == 138
```

To make the investigation easier, I right-clicked the Tree field in the SMB2 packet details and selected **Apply as Column**. This allowed me to compare the share names and filenames directly in the packet list.

![SMB network share](../../../assets/images/cyberd/PsExec/image%201.png)

*Figure 6: SMB2 traffic associating the executable with the administrative share.*

Although packet 142 also shows `ADMIN$`, it is a Close request. Packet 144 is more relevant because the Create request directly associates `PSEXESVC.exe` with the share.

`ADMIN$` is a default Windows administrative share that normally provides access to the Windows directory. The observed request associates the executable with this share.

**Answer: `ADMIN$`**

## Q6 — Network share used for communication

> We must identify the network share used to communicate between the two machines. Which network share did PsExec use for communication?

This question is similar to Q5, but instead of file access, we are looking at communication between processes.

From the earlier Tree Connect traffic, we already saw both `ADMIN$` and `IPC$`. The following filter isolates the IPC$ connection request and response:

```text
frame.number == 134 || frame.number == 135
```

IPC stands for Interprocess Communication. Unlike a regular shared directory, IPC$ provides a communication interface, including access to named pipes.

| Share | Purpose |
| --- | --- |
| `ADMIN$` | Administrative file access |
| `IPC$` | Interprocess communication |

The Tree Connect exchange identifies IPC$ as a contacted share. This is consistent with its communication purpose; the exchange alone does not establish the contents of subsequent communication.

**Answer: `IPC$`**

## Q7 — Second target hostname

> Now that we have a clearer picture of the attacker's activities on the compromised machine, it's important to identify any further lateral movement. What is the hostname of the second machine the attacker targeted to pivot within our network?

Going back to Q1, the second destination contacted by `10.0.0.130` was `10.0.0.131`. Since we already know how to identify a hostname from Q2, I used the same approach and changed the source IP address.

```text
ip.src == 10.0.0.131 && ntlmssp.messagetype == 2
```

![Second target hostname](../../../assets/images/cyberd/PsExec/image%202.png)

*Figure 7: Investigation of the second target's NTLM challenge messages.*

The hostname recorded in my results was `MARKETING-PC`. This identifies the second suspected target, rather than proving that it was successfully compromised.

**Answer: `MARKETING-PC`**

## Indicators and investigation summary

| Indicator | Value |
| --- | --- |
| Suspected source | `10.0.0.130` (HR-PC) |
| First target | `10.0.0.133` (SALES-PC) |
| Second target | `10.0.0.131` (MARKETING-PC) |
| SMB account | `ssales` |
| Service executable | `PSEXESVC.exe` |
| Observed administrative shares | `ADMIN$`, `IPC$` |

The main thing I learned from this lab is that we do not need to inspect every packet individually. Understanding what each protocol and operation does helps us narrow down the traffic and find the relevant evidence. It is also important to distinguish a connection attempt or file creation request from proof of successful compromise.
