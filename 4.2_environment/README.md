
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)
- 
 - 282 Data Centers situated world wide (https://www.equinix.com/data-centers/expansions)
- 95 Data Centers in the US with 2,785 MW (https://usdatamap.com/company/equinix)
- 4.6 billion litres of water consumed in 2024 with 0.95 WUE efficiency (https://www.equinix.com/resources/data-sheets/sustainability-data-summary)


### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

Location based emissions quantify scope 2 GHG emissions on average energy generation emission factors for geographic locations applied to any electricty grid and shows intensity of grids where operations occur. Whilst the market based emissions are from GHG emission rate in contractual instruments for Scope 2 Quality Criteria applying to any operations in markets that provide consumer choice of different electric productions or data and show corporate procurement actions and opportunities to influence electricity suppliers and supply. Location based method is more useful for engineers so risk and opportunities are aligned with local grid resources and emissions.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

Latency sensitive tasks need quick responses which are done with on-device processes or near-edge offloading computing. On-device processing maintains consistency latency in even suboptimal network conditions, while offloading enhances accuracy and throughput in optimal network environments [(4)](https://researchprofiles.tudublin.ie/en/publications/latencysustainability-trade-offs-inon-device-vs-near-edge-offload/).
But because of the demand of these workloads, it increases the carbon footprints forcing carbon-aware techniques are needed to exploit application-specific opportunities to reduce operational and embodied carbon footprints. [(5)](https://arxiv.org/abs/2609.03270) Whilst water withdrawals integrated to demanding processes and workloads are still a challenge [(6)](https://unu.edu/inweh/collection/environmental-cost-of-AIs-Enrgy-Use-Carbon-water-and-land-footprints) that latency should be stable and streamlined so that carbon trade offs and water usage are minimized.

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

- 8200 tons CO2e a year from a 2022 report (https://climate-news.co.uk/2022/12/08/twitter-and-its-heavy-digital-carbon-footprint/)
- Single tweet post 0.026g CO2e (https://envirotecmagazine.com/2022/12/08/tracking-the-ecological-cost-of-a-tweet/)

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

Dominant workloads for Twitter (X) is the Grok AI and a realistic way to work to reduce LB emissions is to report carbon footprint of these computing activities [(9)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8452068/).
Whilst the video streaming side of X (formerly Twitter) has higher demands from subscription users with higher quality and longer videos to process, a good way to reduce LB emissions is energy efficient improvements with cleaner energy sources and energy efficient hardware for servers and computing and monitoring how power is used in it's infrastructure [(10)](https://www.evernex.com/industry-guide/it-infrastructure-carbon-footprint-reduction/).

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

X Corp leases capacity in QTS Data Centers in the metropolitan area of Atlanta Georgia, they also lease 50 megawatts of power capacity at Digital Realty owned Data centers in Hillsboro, Oregon as they have abundant hydroelectric power. They should report the power usage and efficiency of all their data centers not just the ones mentioned and the WUE on peak day capacity situations.

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*

transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*
Equinix should open carbon-aware job slots, the only closely related job types are their energy and operations positions.
Equinix have already disclosed their region level location based emissions, heat-reuse, and published their WUE of 0.91 L/kWh.

- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

Lower the promotion of their AI, Grok for users of the website to lighten edge computing loads and on-device processes of their hardware. Twitter may also implement lightweight formats with good compression such as WebP, AVIF and AV1 for more efficient loading and less demand on their systems.

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

[1] “Expanding Global Digital Infrastructure,” US English, Mar. 03, 2026. https://www.equinix.com/data-centers/expansions (accessed Dec. 11, 2026).

[2] USDataMap, “US Data Center Locations Database 2026,” USDataMap. https://usdatamap.com/company/equinix (accessed Dec. 11, 2026).

[3] “Sustainability Data,” US English, Apr. 21, 2025. https://www.equinix.com/resources/data-sheets/sustainability-data-summary (accessed Dec. 11, 2026).

[4] H. Khan, S. Iftikhar, S. Davy, and J. G. Breslin, “Latency–Sustainability Trade-Offs in On-Device Vs. Near-Edge Offloaded Semantic Segmentation,” Communications in Computer and Information Science, pp. 361–375, 2026, doi: 10.1007/978-3-032-25809-0_29.

[5] T. B. Hewage, S. Ilager, M. R. Read, P. Arroba, and B. Rajkumar, “Carbon-Aware Resource Management for Latency-Sensitive Cloud Computing Environments: A Taxonomy and Future Directions,” Sept. 03, 2026. Accessed: Dec. 11, 2026. [Online]. Available: https://arxiv.org/abs/2609.03270v3

[6] “Environmental Cost of Artificial Intelligence: Carbon, Water, and Land Footprints,” United Nations University, Nov. 12, 2026. https://unu.edu/inweh/collection/environmental-cost-of-AIs-Enrgy-Use-Carbon-water-and-land-footprints (accessed Dec. 11, 2026).s

[7] GRCEditor, “Twitter and Its Heavy Digital Carbon Footprint,” Climate & Environment News, Dec. 08, 2022. https://climate-news.co.uk/2022/12/08/twitter-and-its-heavy-digital-carbon-footprint/ (accessed Dec. 11, 2026).

[8] P. Marsh, “The Ecological Cost of a Tweet | Envirotec,” envirotecmagazine.com, Dec. 08, 2022. https://envirotecmagazine.com/2022/12/08/tracking-the-ecological-cost-of-a-tweet/ (accessed Dec. 11, 2026).

[9] L. Lannelongue, J. Grealey, A. Bateman, and M. Inouye, “Ten Simple Rules to Make Your Computing More Environmentally Sustainable,” PLOS Computational Biology, vol. 17, no. 9, p. e1009324, Sept. 2021, doi: 10.1371/journal.pcbi.1009324.

[10] lucinda, “IT Infrastructure Carbon Footprint Reduction Strategies for Businesses,” Evernex, July 2026. https://www.evernex.com/industry-guide/it-infrastructure-carbon-footprint-reduction/ (accessed Dec. 11, 2026).


> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*

- <img width="877" height="396" alt="image" src="https://github.com/user-attachments/assets/63b749f2-caeb-42ca-8384-f57455663611" />

- <img width="915" height="695" alt="image" src="https://github.com/user-attachments/assets/bb601dbd-770a-47ad-a79d-0c4a21fc1208" />


- <img width="404" height="248" alt="image" src="https://github.com/user-attachments/assets/92b81412-f123-457e-bde2-b670f9d9f8fa" />

- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*
- LB, Location Based
- MB, Market Based
- WUE, Water Use Efficiency
- MW, Megawatts
- GHG, Green House Gases
- L/kWh, Liter per kilowatt-hour

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
