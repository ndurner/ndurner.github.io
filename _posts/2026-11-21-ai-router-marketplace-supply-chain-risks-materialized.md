---
title: "AI router & marketplace supply chain risks materialized"
date: 2026-11-21
last_updated: 2026-11-21T14:00:11+00:00
author: "Nils Durner"
redirect_to:
  - https://ndurner.substack.com/p/ai-router-and-marketplace-supply
tags: [Substack]
excerpt: "Earlier this year, reporting on prompt harvesting and credential theft in LLM traffic largely centered on shady grey-market resellers - such as Chinese “transfer stations” selling 90%-off Claude access or fraudulent discount brokers. New research and disclosures this week show that those supply-chain risks extend into standard AI routing and hosting infrastructure. Cybersecurity researcher HD Moor"
substack_url: "https://ndurner.substack.com/p/ai-router-and-marketplace-supply"
canonical_url: "https://ndurner.substack.com/p/ai-router-and-marketplace-supply"
sitemap: false
---

Earlier this year, [reporting](https://www.tomshardware.com/tech-industry/artificial-intelligence/chinese-grey-market-sells-claude-api-access-at-90-percent-off-through-proxy-networks-that-harvest-user-data) on prompt harvesting and credential theft in LLM traffic largely centered on shady grey-market resellers - such as Chinese “transfer stations” selling 90%-off Claude access or fraudulent discount brokers. New research and disclosures this week show that those supply-chain risks extend into standard AI routing and hosting infrastructure.

Cybersecurity researcher HD Moore (creator of Metasploit) published research into AI routers and marketplaces, uncovering undisclosed traffic sharing and processing, with variegated security violations - including unauthorized use of disclosed credentials - part of it.

Within the hour, several commenters on X shared notices from OpenRouter that three of its model providers, who are supposed to run inference on their own infrastructure, actually had forwarded requests to the original model maker in China.

## The research report
