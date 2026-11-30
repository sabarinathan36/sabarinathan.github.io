---
layout: news-item
title: "New Balance Japan Breach Exposes 3.74M Records Via Third-Party Provider"
date: 2026-11-30 09:00:00 +0530
category: "Data Breach"
summary: "According to BleepingComputer, New Balance Japan suffered a third-party data breach impacting 3.74 million customer records. The compromise originated from unauthorised access to KARTE, a customer analytics service managed by Japanese firm PLAID, Inc."
source: "BleepingComputer"
source_url: "https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/"
source_title: "New Balance Japan suffers breach exposing 3.7 million customer records"
---

## Background

New Balance Japan operates as a subsidiary of Boston-based athletic footwear and apparel enterprise New Balance, which records global annual sales exceeding $9.2 billion. To support its digital operations, the official online store in Japan integrated KARTE, a customer analytics and marketing platform provided by Japanese software vendor PLAID, Inc. According to BleepingComputer, third-party marketing services frequently process critical customer analytics, making vendor security management a vital component of enterprise digital transformation.

## What happened

According to BleepingComputer, service provider PLAID, Inc. notified New Balance Japan that an unauthorised third party had gained access to its KARTE platform. A subsequent internal investigation confirmed that customer data shared with the service was compromised during the incident, exposing 3.74 million records associated with the official New Balance Japan online store.

New Balance Japan stated that the affected information excludes full names, telephone numbers, credit card details, and account passwords. However, the breach did expose hashed email addresses. Although New Balance stated that these hashed emails cannot be decrypted, the company did not disclose the specific hashing method used to protect the data.

Following the discovery, New Balance announced plans to email impacted customers directly. The retailer reminded consumers that it never requests bank account details, credit card numbers, PINs, verification codes, or passwords over the phone, email, SMS, or other channels. The firm advised customers to watch for impersonation attempts, avoid clicking links or opening attachments in suspicious messages, and report fraudulent communications to customer support.

## Who is affected

According to BleepingComputer, the breach affects 3.74 million online store customers and registered members of New Balance Japan. Furthermore, an update from PLAID on 20 November revealed that the KARTE security incident impacts 570 companies in Japan. Other notable affected organisations include ZOZO (15.18 million ZOZOTOWN users and 13.93 million WEAR users exposed), DHC (19.11 million records), Sumitomo Mitsui Banking Corp. (14 million records), Peach Aviation (9.44 million records), World Co. (9.32 million records), EPOS Card (8.5 million records), Shimamura (7 million records), and Goldwin (3.66 million records).

## Why it matters

According to BleepingComputer, this breach demonstrates the severe supply chain risks associated with relying on third-party SaaS vendors and customer analytics platforms. Even when an organisation maintains secure internal systems, vulnerabilities within external service providers can expose millions of customer records. For CIOs and IT leadership, it highlights how third-party marketing integration can become an unplanned vector for enterprise data leakage.

Beyond immediate operational disruptions, third-party breaches expose customers to heightened risks of social engineering and impersonation phishing. Although passwords and financial details remained uncompromised in this instance, exposed consumer contact logs and hashed identifiers create reputational risks that require swift communication and active monitoring.

## What to do now

1. Conduct thorough vendor risk assessments for all third-party customer analytics and marketing platforms integrated into business systems.
1. Limit the scope of sensitive customer data shared with external SaaS providers to maintain strict data minimization principles.
1. Review and document encryption standards and hashing methods used across all customer-facing applications and data pipelines.
1. Establish clear protocols for notifying affected users promptly during vendor supply chain security incidents.
1. Educate corporate teams and customers on identifying suspicious communications and potential impersonation attempts.

## Key takeaways

* A third-party breach at PLAID's KARTE platform affected 570 companies in Japan, according to BleepingComputer.
* New Balance Japan suffered an exposure of 3.74 million customer records, though passwords and financial data were not breached.
* Enterprise supply chain risk management must continuously audit third-party SaaS platforms to prevent customer data leakage.

