
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

Data centres and digital platforms consume substantial amounts of electricity and water, creating significant environmental challenges. This report evaluates the environmental impacts of Google’s data centres and YouTube’s digital services.

While Google has made progress in renewable energy adoption and water replenishment, its growing electricity demand remains a major concern. In 2025 alone, Google’s data centres consumed approximately 42.4 million MWh of electricity. Similarly, YouTube relies on extensive computing and network infrastructure to stream video content to millions of global users. However, because YouTube does not publish a separate environmental footprint, measuring its standalone ecological impact remains difficult.

To reduce these impacts, Google’s most critical priority should be expanding the use of carbon-free electricity across every hour of the day. Meanwhile, YouTube can lower its environmental footprint without compromising viewing quality by optimizing video delivery efficiency and shifting workloads toward lower-carbon computing regions.

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

Google publishes annual environmental reports containing information about electricity consumption, greenhouse gas emissions and water usage.

The following figures are from Google's 2026 Environmental Report, covering the 2025 reporting year.

Energy consumption:

-Google's data centres consumed approximately 42,415,800 MWh of electricity in 2025.

-Total electricity consumption across Google was approximately 43,586,600 MWh.

-Google matched 100% of its annual electricity consumption with renewable energy purchases in 2025. However, this does not mean that every hour of electricity was carbon-free.

-Google contracted more than 12 GW of additional clean energy in 2025.

Carbon emissions:

Google reports emission under three scopes:

Scope 1: 86,100 tones of CO₂ equivalent (tCO₂e) in 2025, mainly from fuel, heating and refrigerant leakage.
Scope 2(location-based): 15,148,700 tCO₂e.
Scope 2(market-based): 2,815,000 tCO₂e, mainly associated with its supply chain and other indirect activities.
Water consumption:

-Google's data centres withdrew approximately 13,562 million gallons of water in 2025. -They consumed approximately 10,523 million gallons of water. -Google replenished approximately 7,717 million gallons of freshwater, equal to 78% of its reported freshwater consumption for replenishment purposes. -Google also uses water-efficiency measures to reduce the amount of water needed for cooling.

These figures show the Google is investing in renewable energy and water conservative, but its growing infrastructure continues to create environmental pressure.


### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

Location-based (LB) emissions measure electricity emissions according to the actual electricity grid supplying a data centre. Market-based(MB) emissions consider renewable electricity contracts and other qualifying energy purchases.

Location-based emissions are important for engineering decisions because electricity generation changes between regions and throughout the day. Engineers can use this information to choose cleaner regions and schedule flexible workloads when electricity is less carbon-intensive.

Google Cloud provides a Carbon Footprint tool that allows customers to examine both location-based and market-based emissions. Its regional carbon-free energy information also helps customers understand the environmental impact of different cloud regions.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

Google faces several environmental challenges when choosing locations for data centres. Some locations offer faster network connections and lower latency, but their electricity may come from carbon-intensive sources. Other locations may have cleaner electricity but may be further away from users. Therefore, companies must balance network performance, electricity availability and environmental impact. Water is another important concern because some data centres use evaporative cooling systems, which consume water during the cooling process. Air-based or alternative cooling systems can reduce water consumption, although they may increase electricity requirements depending on the climate and design. Water demand may also increase during hot weather when cooling systems work harder. The International Energy Agency highlights that data-centre growth can create local electricity-grid pressure, making better energy planning and flexible operations important.

## 3) Case B — Digital platform

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

YouTube is one of the world's largest video-sharing and streaming platforms. It relies on data centres, internet networks and computing infrastructure to store, process and deliver videos.
YouTube does not publish a separate detailed annual carbon footprint covering its individual energy consumption, water usage and emissions by scope. However, its parent company, Google, publishes environmental information that provides an overview of the wider infrastructure supporting its services

Some relevant figures from Google's 2026 Environmental Report include:

-Google matched 100% of its annual electricity consumption with renewable energy purchases in 2025.

-Google contracted more than 12 GW of additional clean energy in 2025.

-Google's total ambition-based carbon footprint was approximately 14.5 million tCO₂e in 2025.

-Google continues to invest in energy-efficient computing hardware and data-centre infrastructure.

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

YouTube's main workloads include video uploading, video processing, storage, recommendations and video streaming. Video streaming requires continuous computing and network activity to deliver content to users. One realistic way to reduce its environmental impact is to use carbon-aware scheduling for non-urgent activities. For example, background video processing, analytics and data backups could be scheduled during periods when electricity is cleaner. YouTube could also use more efficient video compression to reduce the amount of data transferred without noticeably reducing video quality. These improvements could lower electricity demand while maintaining a good viewing experience. The International Energy Agency identifies workload shifting across locations and time as potential ways to improve data-centre energy flexibility.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

YouTube does not publish separate water consumption or Water Usage Effectiveness(WUE) figures for its platform. However, it relies on Google's wider data-centre infrastructure, which requires water and electricity for cooling and operation. Google reported that its data centres consumed approximately 10,523 million gallons of water in 2025. Water consumption can become a concern when facilities operate in areas experiencing water shortages, particularly during hot weather. YouTube and Google should provide more detailed information about the water used to support video streaming, including regional consumption, cooling methods and peak-day water demand.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

For the operator:

Google should boost its investment in 24/7 carbon-free energy by developing and purchasing renewable power and storage projects in the regions where its data centres operate. Additionally, publishing more granular regional data on water consumption and electricity emissions would help engineers identify cleaner locations and reduce strain on local water supplies.

For the platform:

YouTube should expand carbon-aware scheduling for background tasks like backups, analytics, and video processing, running them during times and in regions with greener electricity. It should also upgrade video compression to minimize unnecessary data transfer without sacrificing quality. Finally, releasing a separate environmental report would help users understand the platform's true ecological impact.

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  

Google (2026). 2026 Environmental Report — Energy and Electricity Consumption. Google Sustainability Report

Google (2026). Environmental Report — Clean Energy and Sustainability Initiatives. Google Sustainability

Google (2026). Environmental Metrics — Greenhouse Gas Emissions. Google Environmental Report, Carbon Footprint

Google (2026). Environmental Metrics — Water Consumption and Replenishment. Google Environmental Report, Water Data

Google Cloud. Carbon Footprint Reporting Methodology. Google Cloud Documentation

International Energy Agency (2025). Energy and AI — Executive Summary. IEA Report

Conclusion:

This report demonstrates that data centres and digital platforms have significant environmental responsibilities. Google has made progress through renewable energy investments, improved computing efficiency and water replenishment. However, increasing electricity demand and water consumption remain important challenges. YouTube can also contribute by improving video delivery efficiency and adopting carbon-aware computing practices. Both companies should continue improving transparency and investing in practical solutions to reduce their environmental impact.

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
