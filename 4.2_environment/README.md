
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** Amazon Web Services(AWS)
- **One digital platform** Netflix

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Data centres and digital platforms play an important role in modern technology, but they also have environmental impacts, particularly through electricity consumption, carbon emissions, and water usage. This report examines Amazon Web Services (AWS) as a data-centre operator and Netflix as a digital platform.AWS reported a global Power Usage Effectiveness (PUE) of 1.14 in 2025, showing efficient use of electricity in its data centres. Its global Water Usage Effectiveness (WUE) was 0.12 litres per kWh. However, increasing demand for cloud computing and artificial intelligence may increase energy and water requirements. The most impactful improvement for AWS would be to publish more detailed regional carbon and water data to support better decisions

Netflix reported that its total marked based greenhouse gas emissions were approximately 1.09 million tones of CO₂e in 2025. Its streaming infrastructure also depends on data centres and networks. 
The most impactful improvement for Netflix would be to imp-rove the efficiency of its content delivery infrastructure and use low carbon electricity whereever possible.*

---

## 2) Case A — Data‑centre operator: <AWS>

### 2.1 What they report (energy, carbon by scope, water)
Aws and its parent company Amazon publish environmental information in their 2025 Sustainability Report.

**Energy efficiency:** Amazon's Data centres achieved a global average PUE of 1.14 in 2025. This indicates that data centres use electricity efficiently, with relatively low energy overhead for cooling and other operations.

**Carbon emissions:** Amazon reported Scope 1 emissions of 15.37 million tonnes of CO₂e, Scope 2 emossions of 2.74 million tonnes, and Scope 3 emissions of 61.74 million tonnes in 2025. Scope 3 emissions were the largest category.

**Renewable energy**: Amazon matched 100% of the electricity consumed by its operations with renewable energyu sources for the third consecutive year in 2025.

**water efficiency:** AWS achieved a global WUE of 0.12 litres per KWh in 2025, which was a 20% improvement compared with 2024.

**Water reduction:** AWS reduced cooling water use by 938 million litres globally in 2025.

### 2.2 LB vs MB in practice (2–4 sentences)
Location based (LB) emissions measure electricity emissions using the average carbon intensity of the local electricity grid. Market based (MB) emissions reflect electricity purchasing choices, such as renewable energy contracts and energy attribute certificates. 
LB is important for engineering decisions because it shows the actual carbon intensity of the region where a data centre operates. AWS engineers can use LB data to choose lower-carbon regions and schedule workloads during periods when electricity is cleaner. Market based reporting is useful for understanding the impact of renewable energy purchasing

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
AWS must balance data centre location, electricity availability, network latency, and environmental impact. Regions with low carbon electricity may be suitable for background computing workloads, but they may not always be the best location for services requiring low latency. Data centres also require cooling to prevent servers from overheating. Evaporative cooling can reduce electricity consumption but may increase water usage, particularly during hot weather. This can create pressure on local water resources during peak summer periods. AWS reported that 22% of its data-centre water withdrawals in 2025 occurred in high or extremely high water-stress regions.  The US Department of Energy explains that cooling towers use water through evaporation and that improved cooling methods can reduce water and energy consumption.

---

## 3) Case B — Digital platform: <Netflix>

### 3.1 What’s public (policies, metrics)
*Netflix publishesenvironmental information through its Environmental, Social and Governances(ECG) Report.*

**Climate target:** Netflix aims to reduce its emissions by roughly half by 2030.

**Scope 1 emissions:** Netflix reported 38,379 tonnes of CO₂e in 2025 using market based reporting.

**Scope 2 emissions:** Netflix reported 160 tonnes of CO₂e in 2025 using marked based reporting.

**Scope 3 emissions:** Netflix reported 1,053,697 tonnes of CO₂e in 2025 using market based reporting.

**Renewable electricity:** Netflix reported 100% global renewable electricity in 2025.

**Emission reduction:** Netflix's absolute Scope 1 and 2 target based emissions were 16% lower in 2025 compared with 2024.



### 3.2 Operational realities & carbon‑aware opportunities 
*Netflix mainly provides video streaming services, which require content storage, encoding, data centres, content delivery networks, and internet transmission. The energy demand depends on the number of viewers, video quality, network infrastructure, and the electricity source. Netflix can reduce location based emissions by using low carbon regions for non urgent computing tasks, such as content encoding and background analytics. It can also improve the efficiency of its content delivery network by storing content closer to viewers. This reduces unnecessary data transmission and can improve streaming performance. The Carbon Trust's research shows that end-user devices and home routers contribute significantly to the environmental impact of streaming, so improving the efficiency of the whole delivery system is important.*

### 3.3 Water awareness 
*Netflix relies on digital infrastructure, including data centres, to store and deliver video content. Some of this infrastructure may be operated by cloud providers such as AWS or other third-party providers. Data centres require water for certain cooling systems, particularly evaporative cooling. Netflix's public environmental reports do not provide a complete, separate water use figure for its streaming infrastructure. Therefore, it is difficult to determine the exact water footprint of Netflix streaming. Netflix should report the estimated water consumption associated with its cloud and content delivery services, including WUE and peak day water usage where possible. This would help improve transparency and identify water related risks.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: AWS
- *AWS should publish more detailed regional location based carbon emissions, water usage, and peak-day cooling demand data. It should also prioritise data-centre development in regions with lower grid carbon intensity and lower water stress. AWS can further improve its environmental performance by expanding reclaimed water cooling systems and improving server energy efficiency. These actions would help reduce pressure on local electricity grids and water resources while supporting the growth of cloud computing.*  
- **For the platform**: Netflix
- *Netflix should use carbon aware scheduling for non-urgent workloads, such as background content encoding and analytics. These workloads can be scheduled during periods when electricity is cleaner or moved to lower carbon regions without affecting customers' streaming experience. Netflix should also continue improving content delivery network efficiency by caching popular content closer to viewers. Finally, Netflix should publish more detailed information about the energy and water impacts of its streaming infrastructure. This would increase transparency and help the company identify opportunities for improvement.*

---

## References (numbered list with links) 
1. *Amazon 2025. Amazon Sustainainability Reportr 2025.* [https://sustainability.aboutamazon.com/2025-amazon-sustainability-report.pdf)  
2. *Amazon Web Services. (2025)* [https://aws.amazon.com/sustainability/]
3. Us Department of Energy. Cooling Water Efficiency Opportunities for Federal Data Centres. [https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers](url)
4. Netflix. Sustainability.[ https://about.netflix.com/en/sustainability](url)
5. Netflix. (2025). Environmetal, Social and Governance Report 2025. [https://ir.netflix.net/governance/ESG/](url)
6. Carbon Trust. (2021). Carbon Impact of Video Streaming. [https://www.carbontrust.com/our-work-and-impact/guides-reports-and-tools/carbon-impact-of-video-streaming](url)



