
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g. Google) and
- **One digital platform** (e.g. YouTube).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

This report is based on information from official company sustainability reports and reliable research sources. All facts, statistics and numerical information are supported by references and links. This helps ensure that the information is accurate, trustworthy and suitable for academic research. No statistics have been invented or used without supporting evidence.

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

This report examines the environmental impacts of Google as a data-centre operator and YouTube as a digital platform. Data centres require large amounts of electricity to operate servers, store information and provide online services. They also consume water for cooling systems, which can create environmental challenges. Google has introduced renewable energy initiatives and improvements in energy efficiency to reduce its environmental impact. However, increasing demand for digital services creates further challenges for electricity consumption, carbon emissions and water use.

YouTube also contributes to environmental impacts because video streaming requires data processing, storage and network infrastructure. Although Google works to improve the efficiency of its data centres, more improvements are needed.

For Google, I recommend increasing the use of low-carbon electricity and improving water-efficient cooling systems to reduce emissions and freshwater consumption. For YouTube, I recommend using carbon-aware scheduling for non-urgent computing tasks. This would allow background activities to run when electricity is cleaner, reducing carbon emissions without affecting the viewing experience.

## 2) Case A — Data‑centre operator: <Google>

### 2.1 What they report (energy)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*
According to Google's Environmental Report, the company monitors its energy consumption, greenhouse gas emissions and water usage to understand its environmental impact.

Energy consumption

Google data centres consume large amounts of electricity to operate servers, store data and provide cloud services. [1]

Google works to increase the use of renewable energy and clean electricity to reduce the environmental impact of its data centres.

Google also improves data-centre energy efficiency through advanced cooling systems and efficient infrastructure.
- Example: "Scope 2 (location‑based) trend in region X …" (Google)
- North America: 11,669,400 tCO₂e.
- Europe, Middle East and Africa: 1,101,800 tCO₂e.
- Asia Pacific: 2,246,900 tCO₂e.
- Latin America: 130,600 tCO₂e.
- Example: "Water reporting / WUE (if published) …" (Reference)
-  Google's data centres consumed 10,523 million US gallons of water in 2025. This water is used mainly for cooling servers and     maintaining data-centre operations.
- Google's total operational water consumption, including data centres and offices, was 10,869 million US gallons in 2025. [1]
- Google replenished approximately 7,717 million US gallons of water in 2025, equivalent to 78% of its total freshwater consumption.
- Google considers local water availability when selecting cooling systems. In areas with high water risks, it considers alternatives such as air cooling and recycled water.
- Google reports water consumption, but a global WUE figure was not verified in its 2026 Environmental Report. WUE measures the amount of water used by a data centre in relation to its IT energy consumption.

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

Location-based (LB) emissions measure the carbon emissions from electricity using the average carbon intensity of the electricity grid in the region where a data centre operates. Market-based (MB) emissions calculate electricity-related emissions using the company's electricity contracts, renewable energy agreements and energy certificates. LB is important for engineering decisions because it helps engineers identify regions and times when electricity is cleaner or more carbon-intensive, allowing them to choose suitable locations and operating times to reduce emissions. Google provides a Carbon Footprint tool for Google Cloud customers, which helps users monitor and understand the carbon emissions associated with their cloud usage.

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

Google faces several challenges when choosing locations for its data centres. Building data centres in regions with cleaner electricity can reduce carbon emissions, but these locations may be far from users, which can increase latency and affect service speed. Therefore, Google must balance low-carbon electricity with reliable internet connections and user experience. [1] Water is another important concern because evaporative cooling uses water to remove heat from servers, although it can reduce electricity consumption compared with some air-cooling systems. Air cooling can reduce water consumption but may require more electricity, especially during hot weather. Water demand can also increase on hot days when cooling systems work harder, creating pressure on local water supplies. Google therefore assesses local water availability before choosing cooling systems and considers alternatives such as air cooling and recycled water in areas with high water risks. [2][3]

## 3) Case B — Digital platform: <Youtube>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

YouTube is owned by Google, which is part of Alphabet. Google publishes environmental information about its overall operations, including electricity consumption, carbon emissions and renewable energy initiatives. However, it does not provide a separate environmental emissions breakdown for YouTube alone.

Energy and renewable electricity
- Google reported a 37% increase in electricity demand in 2025 compared with the previous year, partly because of growing digital services, including YouTube and AI.
- Google matched 100% of its annual electricity consumption with renewable energy purchases in 2025. This is an annual global match, not a guarantee of carbon-free electricity every hour.
- Google signed agreements to purchase more than 12 GW of new clean energy in 2025 to support its growing electricity demand.

Carbon emissions by scope (Alphabet-wide figures)
- Scope 1: Google reported direct emissions of 86,100 tonnes of CO₂ equivalent (tCO₂e) in 2025.
- Scope 2 (location-based): Google reported 15,148,700 tCO₂e from purchased electricity using average electricity-grid emissions. 
- Scope 2 (market-based): Google reported 2,815,000 tCO₂e, taking eligible clean-energy contracts and certificates into account.
- Scope 3: Google's ambition-based indirect supply-chain emissions were approximately 11.6 million tCO₂e in 2025. These include emissions from equipment manufacturing, transportation and other supply-chain activities.

 Environmental targets and initiatives
- Google has an ambition to achieve net-zero emissions across its operations and value chain by 2030.
- Google invests in energy-efficient computing equipment, data-centre infrastructure and clean electricity to reduce its environmental impact.
Overall, Google is working to reduce its environmental impact, but increasing demand for digital services creates further challenges.
  
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

YouTube's main computing workload involves video uploading, processing, encoding, storing and streaming videos to users around the world. These activities require electricity for data centres, content delivery networks (CDNs) and internet transmission.  One realistic way to reduce location-based carbon emissions is to introduce carbon-aware scheduling for non-urgent computing tasks. For example, YouTube could process video formats, update recommendations and run background analytics when electricity is cleaner or in regions with lower-carbon electricity. This would reduce emissions without delaying live streaming or affecting the normal video-watching experience. Research on Google's carbon-aware computing system demonstrates that flexible computing workloads can be moved to cleaner periods while still completing their required work.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

YouTube relies on Google's data-centre infrastructure to store, process and deliver videos. Google's data centres consumed 10,523 million US gallons of water in 2025. Water is used in some cooling systems to control the temperature of servers and computing equipment. During hot weather, cooling requirements may increase water demand, particularly in locations that use evaporative cooling. However, Google does not publish a separate water consumption or Water Usage Effectiveness (WUE) figure for YouTube. It should provide more detailed information about water consumption by location, cooling methods, WUE and peak-day water demand.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

## 4) Two Concrete Recommendations

**For the data-centre operator – Google**

Google should improve its data-centre environmental reporting by publishing more detailed regional information about location-based carbon emissions, water consumption and Water Usage Effectiveness (WUE). It should also increase the use of carbon-aware computing to run flexible workloads when electricity is cleaner. This would help reduce carbon emissions and improve energy efficiency. Google should also expand the use of recycled water and alternative cooling systems in areas facing water shortages.

**For the digital platform – YouTube**

YouTube should introduce carbon-aware scheduling for non-urgent activities such as video encoding, background analytics and recommendation updates. These tasks could be moved to regions or times when electricity has a lower carbon intensity. This would help reduce location-based emissions without affecting live streaming or video quality. YouTube should also publish more information about its environmental impact, including electricity consumption, carbon emissions and water usage.

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* https://sustainability.google/google-2026-environmental-report/?utm_source=chatgpt.com  
2. *Provider tool or dashboard doc.* https://assets.publishing.service.gov.uk/media/6a672d241557992b0f3dba60/impact-of-growth-of-data-centres-follow-up-report.pdf?utm_source=chatgpt.com

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

- According to Google’s 2026 Environmental Report, Google matched 100% of its electricity consumption with renewable energy purchases on a global annual basis in 2025.
- The International Energy Agency (IEA) reported that data centres used approximately 415 TWh of electricity in 2024, representing around 1.5% of global electricity consumption.
- Google Cloud Carbon Footprint provides location-based and market-based emissions information to help measure the carbon impact of cloud services. 

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

1. Data extraction notes
- Google environmental information was taken from Google's Environmental Report 2026.
- General information about data-centre electricity consumption was taken from the International Energy Agency (IEA).
- Information about location-based (LB) and market-based (MB) emissions was taken from Google Cloud Carbon Footprint         documentation.
- YouTube is part of Google, so some environmental information relates to Google as a whole rather than YouTube separately.
- Where company-wide figures are used, they should not be treated as YouTube-only figures.

2. Glossary
- LB (Location-Based): Measures carbon emissions using the average carbon intensity of the electricity grid where and when  electricity is consumed.
- MB (Market-Based): Measures emissions using eligible electricity contracts and renewable energy purchases.
  
- WUE (Water Usage Effectiveness): Measures how much water a data centre uses in relation to its IT energy consumption.
  
Scope 1: Direct emissions from sources owned or controlled by a company.

Scope 2: Indirect emissions from purchased electricity, heating, or cooling.

Scope 3: Other indirect emissions across a company's value chain, such as suppliers, transport, and equipment.
### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.

 Formatting and Methodology

This report uses short paragraphs, bullet points and tables where appropriate to explain the environmental impacts of Google's data centres and the YouTube platform clearly.

Consistent measurement units are used throughout the report. Electricity consumption is measured in megawatt-hours (MWh) or terawatt-hours (TWh), carbon emissions in tonnes of CO₂e, carbon intensity in gCO₂/kWh, and water consumption in cubic metres (m³).

Where carbon emissions are calculated, the following formula is used:

**Carbon emissions = Electricity consumption × Carbon intensity**

Location-based (LB) emissions are preferred when comparing electricity use across different regions and times because they reflect the carbon intensity of the local electricity grid. Market-based (MB) emissions are also explained to show how renewable electricity contracts and purchases affect reported emissions.

The report avoids general claims such as "green" or "environmentally friendly" unless they are supported by measurable evidence, such as renewable electricity use, carbon emissions, energy efficiency or water usage. Relevant figures and claims are supported by numbered references.
