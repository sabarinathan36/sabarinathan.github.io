---
layout: news-item
title: "WhatsApp Enforces Mandatory iOS Updates as Website-Delivered iPhone Exploits Spread"
date: 2026-12-02 09:00:00 +0530
category: "Cybersecurity"
summary: "Meta-owned WhatsApp will force iPhone users running older operating system versions to update their devices to protect against automated web-based malware attacks. Security researchers have linked these risks to leaked exploit kits that infect iPhones simply when users visit compromised websites or load online advertisements."
source: "The Hacker News"
source_url: "https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html"
source_title: "WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread"
---

## Background

According to The Hacker News, cybercriminals are increasingly exploiting vulnerabilities in older Apple iOS versions through web-based attack vectors that require minimal or no interaction from users. Popular messaging platforms like WhatsApp and Telegram have recently highlighted these risks, warning that simply opening an infected web page can compromise an entire iPhone. Security firms report that the leakage of advanced exploit tools, previously reserved for targeted spyware operations, has made sophisticated mobile malware attacks indiscriminate and widespread across corporate and personal devices.

## What happened

According to The Hacker News, WhatsApp head Kunal Shah confirmed that security flaws in older iOS versions permit malicious websites to compromise iPhones, endangering installed applications including WhatsApp. To mitigate this threat, WhatsApp is mandating that all users running vulnerable iOS versions update their operating systems over the coming weeks, while also requiring updated iOS versions for new account registrations. Telegram leadership issued a similar warning regarding widespread iPhone breaches stemming from web visits.

Security researchers have identified two primary exploit kits driving these infections: Coruna, which targets iOS versions 13.0 through 17.2.1, and DarkSword, which impacts iOS versions 18.4 through 18.7. These kits are being delivered through various methods, including malicious advertising on social media platforms, compromised third-party web services, and expired ad-analytics domains in a campaign known as DeadTag. In one documented incident reported by mobile security firm iVerify, an employee's device was infected twice via malicious Instagram ads, forcing their organisation's security team to perform emergency credential rotations.

Furthermore, researchers disclosed that attackers compromised Optimizely—a popular web experimentation service—by exploiting an account signup vulnerability (CVE-2026-132224, CVSS score: 7.1) to inject malicious JavaScript into legitimate customer websites. This campaign, named OPTIMJACK, exposed visitors of major platforms to payment skimming, data theft, and the automated delivery of iOS exploit kits. Additional investigations indicate that ad-tech infrastructure and platforms like Kissmetrics, StorifyMe, and minute-ly are also being leveraged to distribute these malware payloads.

## Who is affected

This security threat affects iPhone and iPad users operating older iOS releases, specifically iOS versions 13.0 through 17.2.1 targeted by the Coruna exploit kit, and iOS versions 18.4 through 18.7 targeted by DarkSword variants. Organisations whose employees use mobile devices for work are at high risk, alongside visitors to major websites using compromised third-party scripts like Optimizely, Kissmetrics, StorifyMe, and minute-ly. Prominent organisations previously exposed or targeted include Zoom, CNN, Salesforce, IKEA, Al Jazeera, and users across various enterprise and government networks globally.

## Why it matters

For enterprise security teams and business leaders, these developments represent a shift toward zero-click and half-click mobile exploitation delivered via standard web browsing and legitimate advertising channels (malvertising). Because an infection can occur silently when an advertisement loads or when an employee visits a routine website, traditional perimeter defences and basic employee security training are insufficient to stop the initial breach.

Once an iPhone is compromised, attackers can harvest corporate credentials, extract cryptocurrency wallet data, record audio, and capture sensitive communications. This creates severe business risks, including unauthorised corporate network access, financial loss, and critical data breaches through mobile endpoints that often bypass traditional corporate monitoring.

## What to do now

1. Mandate immediate operating system updates across all corporate-managed iPhones and iPads to ensure devices run patched versions of iOS.
1. Enforce Mobile Device Management (MDM) policies that restrict access to enterprise applications from devices running legacy or unsupported iOS versions.
1. Review and audit all third-party JavaScript dependencies, analytics tools, and web experimentation scripts integrated into corporate websites.
1. Implement network-level ad blocking and content filtering on corporate devices to reduce exposure to malicious advertising networks.
1. Establish automated real-time mobile threat monitoring to detect device compromises and trigger immediate credential rotation protocols.

## Key takeaways

* Mobile attacks have evolved into zero-click and ad-delivered threats requiring urgent OS patching.
* Third-party website scripts and ad networks are actively being exploited to distribute iOS malware.
* Enterprise access controls must strictly block unpatched mobile devices from accessing corporate networks.

