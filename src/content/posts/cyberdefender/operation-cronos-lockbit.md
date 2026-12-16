---
title: "Operation Cronos – LockBit Lab"
published: 2026-12-16
description: "Investigate the LockBit ransomware operation, its rise as a ransomware-as-a-service business, the international investigation that disrupted it, and what happened afterwards."
image: ../../../assets/images/header1.jpg
tags: [Blue Team]
tactic: Impact
tools: Google Search, Threat Intelligence Reports, OSINT
category: CyberDefender
draft: false
---

## Introduction

In this lab, I'll be looking into LockBit, one of the most active ransomware groups in the world, and the international law enforcement investigation known as **Operation Cronos**.

The challenge starts with a text file containing a file hash. From there, we'll use OSINT and threat intelligence reports to trace LockBit's origins, its growth, the takedown, and the events that followed.

:::note[About this lab]
Most questions can be answered through public reporting, threat intelligence articles and official law enforcement announcements. Claims made by ransomware groups should be distinguished from independently verified information.
:::

## Part 1: Attribution and Origins

### Q1 — Identifying the ransomware family

Investigators recovered a ransom-related file hash from the compromised environment. Submitting the hash to VirusTotal returns a positive match to a known ransomware family. Which ransomware family are these artifacts associated with?

After extracting the challenge files, I found a SHA-256 hash in the provided text file. I searched for the hash on [VirusTotal](https://www.virustotal.com/) and checked the detection results. The ransomware family identified was **LockBit**.

![The challenge text file containing the supplied file hash.](../../../assets/images/lock1.png)

*Figure 1: The challenge text file containing the supplied file hash.*

**SHA-256 hash:**

```text
9feed0c7fa8c1d32390e1c168051267df61f11b048ec62aa5b8e66f60e8083af
```

![VirusTotal results identifying the sample as LockBit ransomware.](../../../assets/images/lock2.png)

*Figure 2: VirusTotal results identifying the sample as LockBit ransomware.*

**Answer:**

```text
lockbit
```

### Q2 — LockBit's original name

Before the ransomware adopted the brand name identified in Q1, it appeared on Russian-language cybercrime forums under a different name. What earlier name did this ransomware use, and in what year was it first publicly observed on those forums?

I searched for what LockBit was called before it adopted its current name. Kaspersky's article explains that the ransomware was originally known as **ABCD** and first appeared in 2019.

![Kaspersky's overview of LockBit's earlier name and origins.](../../../assets/images/lock3.png)

*Figure 3: Kaspersky's overview of LockBit's earlier name and origins.*

**Source:** [Kaspersky](https://www.kaspersky.com/resource-center/threats/lockbit-ransomware)

**Answer:**

```text
abcd,2019
```

### Q3 — The beginning of Ransomware-as-a-Service

The ransomware’s transformation from a standalone malware family into a scalable criminal business began when it formalized its affiliate model, recruiting other cybercriminals to deploy its tools in exchange for a cut of ransom payments. When did LockBit formally launch its Ransomware-as-a-Service operations?

I found an article from Akamai that traces LockBit's development from its earlier version. An advisory from the Australian Cyber Security Centre also records affiliate activity from January 2020, which supports the answer.

![Akamai's timeline of the early LockBit ransomware variants.](../../../assets/images/lock4.png)

*Figure 4: Akamai's timeline of the early LockBit ransomware variants.*

:::note[Timeline]
ABCD was first observed in 2019. LockBit affiliate activity is documented from January 2020.
:::

**Source:** [Akamai](https://www.akamai.com/glossary/what-is-lockbit-ransomware)

**Additional reference:** [Australian Cyber Security Centre — Understanding LockBit](https://www.cyber.gov.au/advisory/understanding-ransomware-threat-actors-lockbit)

**Answer:**

```text
2020
```

## Part 2: From RaaS Business to Market Leader

### Q4 — Financial impact on Atento

SOCRadar’s LockBit 3.0 profile describes the financial impact of a 2021 LockBit attack against Atento, a customer relationship management company. The report notes that the incident caused both revenue loss and mitigation expenses, showing that the cost of ransomware can extend beyond the ransom itself. According to SOCRadar’s LockBit 3.0 profile, how many million dollars in total financial loss did Atento report from the 2021 LockBit attack?

The question refers to SOCRadar's LockBit profile. I found the reported financial loss in an article from MSSP Alert. It includes both lost revenue and the costs of responding to the incident.

![Reporting on the financial losses Atento incurred following the ransomware incident.](../../../assets/images/lock5.png)

*Figure 5: Reporting on the financial losses Atento incurred following the ransomware incident.*

**Source:** [MSSP Alert](https://www.msspalert.com/news/lockbit-ransomware-attack-costs-crm-services-provider-over-42-million)

**Answer:**

```text
42.1
```

### Q5 — Triple extortion

LockBit’s core extortion model was double extortion: encrypt the victim’s systems and steal data, then threaten to publish it unless the ransom was paid. In some cases, operators added a third pressure tactic, making the model triple extortion. What third pressure tactic did LockBit add to double extortion?

I searched for LockBit's third extortion tactic. Besides encrypting systems and threatening to leak stolen data, the group also used distributed denial-of-service (DDoS) attacks to put additional pressure on victims.

![An article describing DDoS as an additional extortion tactic.](../../../assets/images/lock6.png)

*Figure 6: An article describing DDoS as an additional extortion tactic.*

**Source:** [X-PHY](https://x-phy.com/blog/lockbit-ransomware-gang-uses-advanced-triple-extortion-tactics-for-cyber-attacks/)

**Answer:**

```text
DDOS
```

### Q6 — The LockBit tattoo campaign

LockBit’s administrators treated the group’s brand as something worth promoting. In 2022, LockBitSupp — the online identity used by the person who built, ran, and spoke for LockBit — ran a publicity campaign offering money to anyone willing to get the LockBit logo permanently tattooed on their body. How many dollars did LockBitSupp offer for getting a LockBit logo tattoo?

Reuters reported that LockBit offered **$1,000** to people willing to get its logo tattooed. It was a publicity stunt intended to promote the group's brand.

![Reuters reporting on LockBit's tattoo publicity campaign.](../../../assets/images/lock7.png)

*Figure 7: Reuters reporting on LockBit's tattoo publicity campaign.*

**Source:** [Reuters](https://www.reuters.com/technology/lockbit-hackers-swagger-display-after-police-leak-identities-online-2024-02-20/)

**Answer:**

```text
1000
```

### Q7 — LockBit's global dominance

By the time LockBit matured, it was no longer an emerging threat but one of the most widely deployed ransomware families in the world. In what year did LockBit become the most deployed ransomware variant globally?

After reading more about LockBit, I found that 2022 was the year it became the most widely deployed ransomware variant globally. Akamai's overview also mentions this.

![Akamai's overview noting LockBit's prevalence in 2022.](../../../assets/images/lock8.png)

*Figure 8: Akamai's overview noting LockBit's prevalence in 2022.*

**Source:** [Akamai](https://www.akamai.com/glossary/what-is-lockbit-ransomware)

**Answer:**

```text
2022
```

### Q8 — LockBit's activity in 2023

In its Ransomware Trends and Statistics 2023 Report, Cyberint described LockBit as the most active ransomware group of 2023, continuing the dominance it gained after Conti shut down. The report measured LockBit’s activity by both victim count and share of monitored ransomware attacks. How many victims did Cyberint attribute to LockBit in 2023, and what percentage of total monitored ransomware attacks did that represent?

For this question, I referred to Cyberint's 2023 ransomware statistics report. It attributed 1,047 victims to LockBit, representing 24% of the attacks it monitored.

![Cyberint's 2023 ransomware statistics showing LockBit's reported victim count and share of monitored attacks.](../../../assets/images/lock9.png)

*Figure 9: Cyberint's 2023 ransomware statistics showing LockBit's reported victim count and share of monitored attacks.*

**Source:** [Cyberint](https://cyberint.com/blog/research/ransomware-trends-and-statistics-2023-report/)

**Answer:**

```text
1047,24
```

## Part 3: Peak Activity and High-Profile Incidents

### Q9 — The Royal Mail incident

In January 2023, LockBit hit a major UK national institution in an attack that caused immediate and visible disruption to the public. Which UK institution was hit, resulting in severe disruption to international deliveries?

I found a BBC report covering the LockBit attack on Royal Mail, which disrupted international deliveries in January 2023.

![BBC reporting on the Royal Mail ransomware incident.](../../../assets/images/lock10.png)

*Figure 10: BBC reporting on the Royal Mail ransomware incident.*

**Source:** [BBC](https://www.bbc.com/news/technology-68344987)

**Answer:**

```text
Royal Mail
```

### Q10 — The TSMC ransom demand

In June 2023, LockBit claimed to have breached TSMC, the world’s largest semiconductor manufacturer. The claim was later clarified as a supplier breach rather than a direct compromise of TSMC itself, but LockBit still used TSMC’s name to issue one of its largest public ransom demands. How many million dollars did LockBit demand in this incident?

Bitdefender covered LockBit's $70 million ransom demand. However, the affected organisation was a supplier, rather than TSMC's own systems.

![Bitdefender's coverage of LockBit's ransom demand and the supplier breach.](../../../assets/images/lock11.png)

*Figure 11: Bitdefender's coverage of LockBit's ransom demand and the supplier breach.*

:::important
A ransomware group's claim about a target does not necessarily mean the named organisation was directly compromised.
:::

**Source:** [Bitdefender](https://www.bitdefender.com/en-us/blog/hotforsecurity/tsmc-refuses-to-pay-70-million-ransom-after-lockbit-falsely-claims-its-affiliates-hacked-the-giant-chipmaker)

**Answer:**

```text
70
```

### Q11 — The ICBC incident

In November 2023, LockBit hit the US broker-dealer of a major international bank. The attack disrupted systems and affected settlement of more than $9 billion worth of Treasury-backed securities. Which bank’s US broker-dealer was attacked?

A Reuters report describes how the attack on the US broker-dealer of the Industrial and Commercial Bank of China (ICBC) disrupted securities settlement.

![Reuters reporting on the disruption to financial markets following the ICBC incident.](../../../assets/images/lock12.png)

*Figure 12: Reuters reporting on the disruption to financial markets following the ICBC incident.*

**Source:** [Reuters](https://www.reuters.com/technology/cybersecurity/market-inside-wall-streets-scramble-after-icbc-hack-2023-11-13/)

**Answer:**

```text
Industrial and Commercial Bank of China
```

### Q12 — The Boeing data leak

Also in November 2023, LockBit published stolen internal data from one of the world’s largest aerospace companies after ransom negotiations broke down. Which aerospace company did LockBit leak data from?

I found a report describing the data leak involving Boeing in November 2023, after negotiations with LockBit broke down.

![Reporting on the Boeing incident and the publication of stolen data.](../../../assets/images/lock13.png)

*Figure 13: Reporting on the Boeing incident and the publication of stolen data.*

**Source:** [Cloudskope](https://www.cloudskope.com/breaches/boeing-lockbit-2023)

**Answer:**

```text
Boeing
```

## Part 4: Operation Cronos — Investigation and Public Takedown

### Q13 — The opening of the Eurojust case

While LockBit was posting victims to its leak site and collecting ransoms, the damage it was inflicting had reached a scale that demanded an unprecedented response. Thousands of victims, hundreds of millions of dollars in ransom payments, and affiliates operating across every continent. No single agency had the reach, the jurisdiction, or the resources to take this ransomware group on alone. The response was a coordinated international task force. That task force became Operation Cronos. When was the Eurojust case for Operation Cronos officially opened?

For this part of the lab, I referred to Eurojust's official announcement. The case was opened in April 2022, well before the operation became public.

![Eurojust's announcement providing the date when the case was opened.](../../../assets/images/lock14.png)

*Figure 14: Eurojust's announcement providing the date when the case was opened.*

**Source:** [Eurojust](https://www.eurojust.europa.eu/news/eurojust-supports-international-operation-against-worlds-largest-ransomware-group)

**Answer:**

```text
2022-04
```

### Q14 — Countries in the core task force

Operation Cronos required sustained coordination across law-enforcement agencies, prosecution authorities, and technical teams from multiple countries. How many countries participated as core taskforce members?

Eurojust's announcement identifies ten countries as members of the core task force.

![Eurojust's description of the international task force.](../../../assets/images/lock15.png)

*Figure 15: Eurojust's description of the international task force.*

**Source:** [Eurojust](https://www.eurojust.europa.eu/news/eurojust-supports-international-operation-against-worlds-largest-ransomware-group)

**Answer:**

```text
10
```

### Q15 — The agency leading Operation Cronos

Multiple agencies across the world contributed to the operation, but one national agency led the overall effort. Which UK agency led Operation Cronos?

The same Eurojust announcement identifies the UK's National Crime Agency (NCA) as the agency that led the operation.

![Eurojust's announcement identifying the NCA as the lead agency.](../../../assets/images/lock16.png)

*Figure 16: Eurojust's announcement identifying the NCA as the lead agency.*

**Source:** [Eurojust](https://www.eurojust.europa.eu/news/eurojust-supports-international-operation-against-worlds-largest-ransomware-group)

**Answer:**

```text
National Crime Agency
```

### Q16 — The public seizure of LockBit's websites

After a long covert investigation, Operation Cronos moved into its public phase. On that day, LockBit's dark web sites began showing signs of disruption — first, users encountered connection errors, then something the criminal underground had never seen before: a law enforcement seizure banner replacing LockBit's own leak site, displaying the flags and badges of every agency that had taken part in the operation. On what date did the seizure banner appear on LockBit's sites?

Trend Micro's analysis describes the public disruption of LockBit's infrastructure on 19 February 2024. The group's leak site was replaced with a law enforcement seizure banner.

![Trend Micro's timeline of the public disruption in February 2024.](../../../assets/images/lock17.png)

*Figure 17: Trend Micro's timeline of the public disruption in February 2024.*

![The law enforcement seizure banner that replaced LockBit's leak site.](../../../assets/images/lock18.png)

*Figure 18: The law enforcement seizure banner that replaced LockBit's leak site.*

:::important[Operation Cronos]
The public takedown was a significant disruption of LockBit's infrastructure, but it did not mean the group had permanently ceased operating.
:::

**Source:** [Trend Micro](https://www.trendmicro.com/en/research/24/c/operation-cronos-aftermath.html)

**Answer:**

```text
2024-02-19
```

### Q17 — Seized server infrastructure

Europol's official post-operation disclosure revealed the full technical scope of what Operation Cronos had dismantled — not just a website takedown, but a simultaneous strike against LockBit's entire server infrastructure across multiple countries. How many total servers were seized, and across how many countries?

Akamai's analysis reports that 34 servers were seized across eight countries: the Netherlands, Germany, Finland, France, Switzerland, Australia, the United States and the United Kingdom.

![Akamai's summary of the servers seized during Operation Cronos.](../../../assets/images/lock19.png)

*Figure 19: Akamai's summary of the servers seized during Operation Cronos.*

**Source:** [Akamai](https://www.akamai.com/blog/security/learning-from-the-lockbit-takedown)

**Answer:**

```text
34,8
```

### Q18 — Frozen cryptocurrency accounts

In addition to seizing servers, Operation Cronos included a financial-disruption component targeting cryptocurrency infrastructure used in ransom payment flows. Over how many cryptocurrency accounts were frozen as part of the operation?

The operation also targeted LockBit's financial infrastructure. Akamai's article states that more than 200 cryptocurrency accounts were frozen.

![Reporting on the financial disruption and the frozen cryptocurrency accounts.](../../../assets/images/lock20.png)

*Figure 20: Reporting on the financial disruption and the frozen cryptocurrency accounts.*

**Source:** [Akamai](https://www.akamai.com/blog/security/learning-from-the-lockbit-takedown)

**Answer:**

```text
200
```

### Q19 — Arrests in Europe

This disruption was also paired with physical arrests of suspected LockBit-associated actors in Europe, made at the request of French judicial authorities. In which two countries were LockBit actors arrested during the operation?

Akamai also reports arrests of suspected LockBit-associated individuals in Poland and Ukraine.

**Source:** [Akamai](https://www.akamai.com/blog/security/learning-from-the-lockbit-takedown)

**Answer:**

```text
Poland, Ukraine
```

## Part 5: The Impact of Operation Cronos

### Q20 — Recovered decryption keys

One of the most direct outcomes of Operation Cronos was the recovery of decryption keys from LockBit’s seized infrastructure, giving victims a way to recover data without paying a ransom. Over how many decryption keys did the NCA recover?

One of the most significant outcomes for victims was the recovery of more than 1,000 decryption keys, which offered affected organisations a chance to recover their data without paying a ransom.

**Source:** [Akamai](https://www.akamai.com/blog/security/learning-from-the-lockbit-takedown)

**Answer:**

```text
1000
```

### Q21 — Victims and affiliate accounts

Trend Micro also published a detailed analysis of what investigators found inside LockBit's seized infrastructure. When investigators accessed the admin panel, they found two numbers that revealed the true scale of the operation from the inside — the number of victims recorded by LockBit itself and the number of affiliate accounts registered on the platform. What were those two numbers?

Trend Micro's analysis discusses the records recovered from LockBit's administration panel. The lab asks for two figures: 1,912 victims and 193 registered affiliate accounts.

![The victim count recorded in LockBit's recovered infrastructure.](../../../assets/images/lock21.png)

*Figure 21: The victim count recorded in LockBit's recovered infrastructure.*

![The number of affiliate accounts recorded on the platform.](../../../assets/images/lock22.png)

*Figure 22: The number of affiliate accounts recorded on the platform.*

**Source:** [Trend Micro](https://www.trendmicro.com/en/research/24/c/operation-cronos-aftermath.html)

**Answer:**

```text
1912,193
```

### Q22 — The LockBit subgroup led by Bassterlord

Also in Trend Micro analysis, two Russian nationals were indicted and sanctioned by OFAC — the US Treasury's Office of Foreign Assets Control, responsible for enforcing economic and trade sanctions. One of them, Ivan Kondratyev, also known as Bassterlord, led a recognized LockBit subgroup. What was the name of that subgroup?

Trend Micro's analysis also covers the sanctions against two Russian nationals. Ivan Kondratyev, also known as Bassterlord, was associated with the subgroup called the National Hazard Agency.

![Trend Micro's reporting on the subgroup associated with Ivan Kondratyev.](../../../assets/images/lock23.png)

*Figure 23: Trend Micro's reporting on the subgroup associated with Ivan Kondratyev.*

**Source:** [Trend Micro](https://www.trendmicro.com/en/research/24/c/operation-cronos-aftermath.html)

**Answer:**

```text
National Hazard Agency
```

### Q23 — Sanctioned cryptocurrency wallets

As part of the sanctions against Artur Sungatov and Ivan Kondratyev, OFAC included cryptocurrency wallet addresses in their SDN designations to help exchanges and financial institutions block transactions linked to both individuals. How many wallet addresses were included in total?

I found a Blockworks article covering the OFAC sanctions and the ten cryptocurrency wallet addresses associated with the two individuals.

![Blockworks reporting on the wallet addresses included in the sanctions.](../../../assets/images/lock24.png)

*Figure 24: Blockworks reporting on the wallet addresses included in the sanctions.*

**Source:** [Blockworks](https://blockworks.com/news/ofac-sanctions-lockbit-linked-wallets)

**Answer:**

```text
10
```

## Part 6: LockBitSupp's Response and Unmasking

### Q24 — LockBitSupp's response

For a couple of days after Operation Cronos, LockBit was silent. No word, no new victims, no response. But then LockBitSupp reappeared with a bold PGP-signed statement admitting the vulnerability that had allowed law enforcement in — and simultaneously announced that rebuilt infrastructure was back online. On what date did LockBitSupp release this statement?

Trend Micro covers LockBitSupp's statement following the takedown. The statement was released on 24 February 2024 and claimed that the group had restored its infrastructure.

![Trend Micro's coverage of LockBitSupp's post-disruption statement.](../../../assets/images/lock25.png)

*Figure 25: Trend Micro's coverage of LockBitSupp's post-disruption statement.*

**Source:** [Trend Micro](https://www.trendmicro.com/en/research/24/c/operation-cronos-aftermath.html)

**Answer:**

```text
2024-02-24
```

### Q25 — The vulnerability mentioned by LockBitSupp

In his post-disruption statement, LockBitSupp admitted that running an outdated version of PHP had allowed law enforcement to gain access to LockBit’s infrastructure. He named a specific publicly documented vulnerability that he had failed to patch. Which CVE did he claim was used to compromise LockBit’s servers?

While reading Trend Micro's article, I noticed an apparent inconsistency in the CVE number. I checked the identifier separately. My lab notes identify CVE-2023-3824, which LockBitSupp claimed was involved in the compromise.

![Barracuda's discussion of LockBitSupp's claim about outdated PHP software.](../../../assets/images/lock26.png)

*Figure 26: Barracuda's discussion of LockBitSupp's claim about outdated PHP software.*

:::note
The identifier is included because it was attributed to LockBitSupp's statement. The claim itself does not establish the actual method law enforcement used.
:::

**Source:** [Barracuda](https://blog.barracuda.com/2024/02/26/lockbit-to-fbi-cant-stop-me)

**Answer:**

```text
CVE-2023-3824
```

### Q26 — The Fulton County claim

In the same statement, LockBitSupp claimed the FBI acted when it did because LockBit was about to publish stolen documents from a specific US government domain. He framed Operation Cronos not as a law-enforcement victory, but as the FBI protecting politically sensitive material. Which US government domain did LockBitSupp claim the stolen documents came from?

KrebsOnSecurity covered LockBitSupp's claim about stolen documents from Fulton County. The domain mentioned in the statement was fultoncountyga.gov, a local government domain. This was the operator's claim, not an independently established explanation for the timing of Operation Cronos.

![KrebsOnSecurity's reporting on LockBit's Fulton County claims.](../../../assets/images/lock27.png)

*Figure 27: KrebsOnSecurity's reporting on LockBit's Fulton County claims.*

**Source:** [KrebsOnSecurity](https://krebsonsecurity.com/2024/02/fulton-county-security-experts-call-lockbits-bluff/)

**Answer:**

```text
fultoncountyga.gov
```

### Q27 — LockBitSupp's claimed decryptor count

LockBitSupp disputed the FBI’s claims about the number of decryptors obtained and provided his own figures. Across five years of LockBit operations, approximately how many decryptors did LockBitSupp claim existed in total? Enter the number only.

In his response, LockBitSupp disputed the number of decryptors obtained by law enforcement and claimed that around 40,000 existed across five years of operations. This figure came from LockBitSupp himself and should not be treated as independently verified.

![Reporting on LockBitSupp's disputed estimate of the total number of decryptors.](../../../assets/images/lock28.png)

*Figure 28: Reporting on LockBitSupp's disputed estimate of the total number of decryptors.*

**Source:** [Ablative Tech](https://medium.com/ablative-tech/lockbit-servers-revived-responds-to-the-fbi-79694632c0cd)

**Answer:**

```text
40000
```

### Q28 — The identity behind LockBitSupp

Three months after the infrastructure seizure, Operation Cronos entered its second phase. In May 2024, the identity behind the alias LockBitSupp was publicly revealed. Law enforcement charged him with 26 criminal counts carrying a maximum sentence of 185 years in prison, and the US Department of State announced a $10 million reward for information leading to his arrest. Who was identified as LockBitSupp?

The US Department of Justice's announcement identifies Dmitry Yuryevich Khoroshev as the alleged developer and administrator of LockBit, operating under the alias LockBitSupp.

![The Department of Justice announcement identifying the alleged LockBit administrator.](../../../assets/images/lock29.png)

*Figure 29: The Department of Justice announcement identifying the alleged LockBit administrator.*

**Source:** [US Department of Justice](https://www.justice.gov/archives/opa/pr/us-charges-russian-national-developing-and-operating-lockbit-ransomware)

**Answer:**

```text
Dmitry Yuryevich Khoroshev
```

### Q29 — The interview after the unmasking

Despite being unmasked, sanctioned, and indicted, LockBitSupp was not captured. Operating from an unknown location, he agreed to a direct interview with Click Here, denied being the person law enforcement had identified, dismissed Operation Cronos as a bluff, and made clear he had no intention of stopping. When the journalist asked if he had a message for the world, what was his response?

I found the interview published by The Record. Despite the charges, LockBitSupp denied the identification and continued to promote the group. His response to the journalist's final question was:

![The Record's interview with the person using the LockBitSupp alias.](../../../assets/images/lock30.png)

*Figure 30: The Record's interview with the person using the LockBitSupp alias.*

**Source:** [The Record](https://therecord.media/lockbitsupp-interview-ransomware-cybercrime-lockbit)

**Answer:**

```text
Join my affiliate program and get rich with me
```

## Part 7: Post-Cronos — Propaganda, Pressure and Survival

### Q30 — The alleged Federal Reserve breach

One month after the interview, LockBit was back in the headlines, claiming to have breached one of the most significant financial institutions in the world and threatening to release 33 terabytes of stolen banking data containing Americans’ banking secrets if a ransom was not paid within 48 hours. What domain did LockBit list as the breached institution on its leak site in June 2024?

Arete reported that LockBit claimed to have breached the US Federal Reserve and threatened to release stolen banking data. The key detail here is that this was a claim made by the group, not a confirmed breach.

![Reporting on the institution LockBit claimed to have breached.](../../../assets/images/lock31.png)

*Figure 31: Reporting on the institution LockBit claimed to have breached.*

**Source:** [Arete](https://areteir.com/resources/lockbit-claims-to-have-us-federal-reserve-data)

**Answer:**

```text
federalreserve.gov
```

### Q31 — The alleged ransom negotiation offer

Within the 48-hour deadline, a representative of the alleged victim made contact with LockBit to negotiate. LockBit publicly mocked the negotiation on its leak site, suggesting the offer was insultingly low and demanding that the institution replace the negotiator. According to LockBit’s leak-site post, how many dollars had reportedly been offered?

TechRadar covered LockBit's claim about the amount offered during the alleged negotiations. According to the group's account, the offer was $50,000.

![Screenshot referenced for the alleged ransom negotiation offer.](../../../assets/images/lock32.png)

*Figure 32: Screenshot referenced for the alleged ransom negotiation offer.*


**Source:** [TechRadar](https://www.techradar.com/pro/security/lockbit-hackers-claim-to-have-cracked-the-us-federal-reserve)

**Answer:**

```text
50,000
```

### Q32 — The actual source of the released data

After the deadline passed, the story shifted. LockBit had made a dramatic claim about the source of the stolen data, but reporting on the released files told a different story. The data appeared to belong to a different financial institution, making the incident look less like a confirmed breach of a major government body and more like a weakened LockBit trying to generate attention after Operation Cronos. Which financial institution did the released data actually appear to belong to?

Later reporting pointed to Evolve Bank & Trust as the source of the released files, rather than the Federal Reserve.

![Reporting identifying Evolve Bank & Trust as the apparent source of the released data.](../../../assets/images/lock33.png)

*Figure 33: Reporting identifying Evolve Bank & Trust as the apparent source of the released data.*

:::important
The distinction between a claim on a leak site and independently corroborated reporting is especially important in threat intelligence.
:::

**Source:** [Yahoo News](https://www.yahoo.com/news/lockbit-hackers-lied-didnt-hit-135811423.html)

**Answer:**

```text
Evolve Bank & Trust
```

### Q33 — The Evil Corp connection

The pressure on LockBit did not stop. On October 1, 2024, Operation Cronos entered its third phase, revealing that a senior member of another major sanctioned Russian cybercrime organization had been operating as a LockBit affiliate. Which Evil Corp member was identified as a LockBit affiliate?

A subsequent phase of Operation Cronos identified Aleksandr Ryzhenkov, a member of Evil Corp, as an alleged LockBit affiliate.

![Coverage of the October 2024 disclosure linking Ryzhenkov to LockBit.](../../../assets/images/lock34.png)

*Figure 34: Coverage of the October 2024 disclosure linking Ryzhenkov to LockBit.*

**Source:** [Cybersecurity News](https://cybersecuritynews.com/authorities-unmasked-lockbit-affiliate/)

**Answer:**

```text
Aleksandr Ryzhenkov
```

### Q34 — The breach of LockBit's own infrastructure

A year after Operation Cronos, in May 2025, LockBit found itself on the receiving end of another breach. Its dark web infrastructure was compromised, its MySQL database was dumped, and its admin and affiliate panels were defaced with a taunting message. What message was left on LockBit’s compromised panels?

In May 2025, LockBit's own infrastructure was compromised. Trellix's analysis discusses the leaked database and the message left on the group's panels.

![The defacement message left on LockBit's compromised panels.](../../../assets/images/lock35.png)

*Figure 35: The defacement message left on LockBit's compromised panels.*

**Source:** [Trellix](https://www.trellix.com/blogs/research/inside-the-lockbits-admin-panel-leak-affiliates-victims-and-millions-in-crypto/)

**Answer:**

```text
don't do crime crime is bad xoxo from prague
```

### Q35 — The return of LockBit 5.0

After the infrastructure seizure, indictments, unmasking, Federal Reserve embarrassment, and May 2025 database breach, LockBit was still trying to rebuild. In 2025, a new variant emerged: LockBit 5.0. The variant introduced cross-platform encryption capabilities targeting both Windows and Linux systems, including VMware ESXi servers. What was the codename used for LockBit 5.0?

For the final question, I found an article covering the emergence of LockBit 5.0 in 2025. Its reported codename was ChuongDong.

![Reporting on the emergence and codename of LockBit 5.0.](../../../assets/images/lock36.png)

*Figure 36: Reporting on the emergence and codename of LockBit 5.0.*

**Source:** [SC Media](https://www.scworld.com/brief/lockbit-ransomware-reemerges-after-2024-takedown)

**Answer:**

```text
ChuongDong
```

## Conclusion

This lab gave me a better understanding of how LockBit grew into a major ransomware operation and how international law enforcement worked together to disrupt it.

One thing I took away from this lab is the importance of cross-checking threat intelligence. A claim from a ransomware group, a figure published in a report and a finding confirmed by law enforcement are not necessarily the same thing.
