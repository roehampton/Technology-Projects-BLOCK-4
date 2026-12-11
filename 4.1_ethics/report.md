# Group Report — Industry Case Analysis

> Fill in every section. Be precise, cite where relevant, and keep it concise.

## 0) Group & Roles
- Group members: `Srijana Khadka`,'Jaziba Ahmad', `Dipesh Prasad Kushwaha`, `Suraj Prasad Yadav`
- Roles (first half → second half):  
  - Research Lead: `Name` → `Srijana Khadka`, 'Jazba Ahmad' 
  - Discussion Lead: `Name` → `Suraj Prasad Yadav`  
  - Scribe & Synthesiser: `Name` → `Dipesh Prasad Kushwaha`

## 1) Case Summary (≤150 words)
- **Case title:** `Case 1- AI Hiring System and Indirect Discrimination`
- **One-sentence summary: BrightHire Ltd.'s AI recruitment system unfairly disadvantages older applicants and career changers because it learns biased patterns from historical hiring data.
   **Key context & facts (bullet points):**
  - BrightHire Ltd. uses AI to shortlist candidates for developer positions.
  - The system was trained using 10 years of historical hiring data.
  - It favours graduates from certain universities and younger applicants.
  - Applicants aged 45+ and career changers receive lower scores.
  - HR staff spend less time manually reviewing CVs because of the AI system.
  - The company must decide whether to suspend, improve or replace the system.

## 2) Stakeholders
List primary and secondary stakeholders and their interests.
- **Primary:**
- Job applicants: Want fair recruitment opportunities and equal treatment regardless of age or career background.
- HR staff and recruiters: Need an accurate and fair system to help them shortlist candidates.
- BrightHire management: Want to save time, reduce costs and avoid legal problems.
  
- **Secondary:**
- AI developers and technical vendors: Responsible for developing, maintaining and improving the AI system.
- Society: Expects equal employment opportunities and responsible use of AI.
- Universities: May be indirectly affected because the system favours graduates from particular universities.

## 3) Issues Identified
- **Legal**:
- Age Discrimination: The system, disadvantages applicants aged 45+. Age is a protected characteristic under the equality act 2010.
- Indirect discrimination: Historical hiring criteria may put certain groups at a disadvantage.
- Data protection: The company must ensure applicant's personal information is processed fairly and lawfully.
- **Ethical**:
- Fairness: All applicants should have equal opportunities.
- Transparency: Applicants should understand how AI influences recruitment decisions.
- Accountability: BrightHire must take responsibility for unfair decisions made using its AI system.
- Human oversight: Recruiters should review AI recommendations rather than blindly accepting them. 
- **Social**:  
- Inequality: Older workers and career changers may lose employment opportunities.
- Public trust: Unfair AI decisions can reduce people's trust in recruitment technology.
- Social impact: Biased recruitment can increase employment inequality in society.

## 4) Evidence from Sources
> Add brief notes + links. Prefer reputable sources (laws/regulations, ACM/IEEE codes, regulators, case law, academic articles, credible news).
- **Laws/Regulation:**
- Equality Act 2010 – Section 19 (Indirect Discrimination). Protects individuals against indirect discrimination where an apparently neutral workplace practice disadvantages people sharing a protected characteristic, including age, unless the practice can be objectively justified as a proportionate means of achieving a legitimate aim. This is directly relevant to BrightHire's age-related recruitment bias.
Equality Act 2010, Section 19 – UK Legislation
- Equality Act 2010 – Section 13 (Direct Discrimination). Prohibits less favourable treatment because of a protected characteristic. Age discrimination has specific provisions concerning objective justification.
Equality Act 2010 – Full legislation
- UK GDPR – Article 22 (Automated Decision-Making). Restricts certain solely automated decisions that have legal or similarly significant effects. Recruitment decisions made without meaningful human involvement may fall within this restriction. Applicants may have rights to human intervention and to challenge decisions.
ICO – Rights Related to Automated Decision-Making
-  Data Protection Act 2018 and UK GDPR – Data Protection Impact Assessment (DPIA). BrightHire should assess the risks associated with processing applicants' personal data, particularly where automated profiling could significantly affect employment opportunities.
ICO – Legal Framework for AI
- UK Government – Responsible AI in Recruitment. Provides practical guidance on responsible AI procurement, transparency, fairness, data protection and risk assessment in recruitment. It is particularly relevant because it addresses the same industry and application as BrightHire.
Responsible AI in Recruitment – Government guidance (PDF) 

- **Professional codes (ACM/IEEE):**  
-  ACM Code of Ethics and Professional Conduct – Principle 1.4: Be fair and take action not to discriminate. The code explicitly identifies age discrimination and warns that technology can create or reinforce existing inequalities. It also emphasises inclusion and accessible systems. This supports the argument that BrightHire's developers have a professional responsibility to address algorithmic bias.
ACM Code of Ethics – Official PDF
- ACM Code – Principle 1.3: Be honest and trustworthy. Requires computing professionals to communicate system capabilities, limitations and potential problems honestly. BrightHire's vendor should therefore disclose known limitations and potential discriminatory outcomes.
- IEEE Code of Ethics – Principles 1 and 2. Emphasises public welfare, responsible technology development, privacy, integrity and treating all people fairly without discrimination, including on grounds of age. This reinforces the need for developers to consider the wider consequences of recruitment AI.
IEEE Code of Ethics – Official guidance

- **Similar cases / precedents:**  
- Essop and Others v Home Office [2017] UKSC 27. The UK Supreme Court considered indirect discrimination involving an assessment process that disproportionately disadvantaged certain groups, including older candidates. The judgment established that claimants do not necessarily need to explain why a neutral practice causes group disadvantage. This is relevant to BrightHire because its recruitment algorithm may disadvantage older applicants even without explicitly using age as a selection criterion.
UK Supreme Court – Essop v Home Office
- EEOC v iTutorGroup (2023). A US recruitment technology case involving software programmed to automatically reject older applicants. The employer agreed to a settlement of $365,000 and other measures, including anti-discrimination policies, training and monitoring. Although this is a US case rather than a UK legal precedent, it provides a strong practical example of the financial and reputational consequences of discriminatory recruitment technology.
US Equal Employment Opportunity Commission – iTutorGroup settlement 
- **Academic or news articles:**  
-  Fabris et al. (2025), Fairness and Bias in Algorithmic Hiring: A Multidisciplinary Survey. ACM Transactions on Intelligent Systems and Technology. This academic survey examines fairness problems in algorithmic recruitment and highlights the tension between using AI to reduce human bias and the risk of automating existing discrimination. It is particularly useful for explaining why historical hiring data can produce unfair outcomes.
Academic article – DOI: 10.1145/3696457
- Fabris et al. (2025), Fairness and Bias in Algorithmic Hiring: A Multidisciplinary Survey. ACM Transactions on Intelligent Systems and Technology. This academic survey examines fairness problems in algorithmic recruitment and highlights the tension between using AI to reduce human bias and the risk of automating existing discrimination. It is particularly useful for explaining why historical hiring data can produce unfair outcomes.
Academic article – DOI: 10.1145/3696457 

## 5) Analysis & Trade-offs
Address:
- Where does existing law provide clarity or constraints?
- Existing UK legislation provides several important protections:

The Equality Act 2010 clearly identifies age as a protected characteristic and prohibits unlawful direct and indirect discrimination.

Section 19 requires employers to consider whether apparently neutral recruitment practices create disadvantages for particular protected groups and whether those practices can be objectively justified.

UK data protection law places restrictions and safeguards on certain automated decisions that significantly affect individuals.

The ICO expects organisations to consider fairness, transparency, accountability and appropriate human involvement when using AI.

The law does not prohibit all AI-based recruitment. However, employers remain responsible for ensuring their recruitment processes comply with relevant legislation.

One important distinction is that university attended is not itself a protected characteristic under the Equality Act. However, university-based selection criteria could contribute to discrimination involving protected groups.

Legal uncertainty: Whether BrightHire's ranking process falls within the rules on solely automated decision-making depends on the actual level of human involvement and the effect of the decisions. The precise current statutory position should also be checked against amendments introduced by the Data (Use and Access) Act 2025 and their commencement provisions.

- What ethical tensions remain after legal compliance?
- Even if BrightHire satisfies its legal obligations, several ethical questions remain:

Fairness versus efficiency: Is it acceptable to exclude potentially qualified applicants simply to reduce recruitment costs and processing time?

Human judgement versus automation: Should recruiters rely on algorithmic recommendations when they know the model has inherited historical bias?

Transparency versus commercial confidentiality: How much information should the company disclose about its algorithm without revealing confidential vendor technology?

Consistency versus individual circumstances: AI provides standardised assessments, but may fail to recognise unusual career paths, transferable skills and professional experience.

Innovation versus responsibility: Should organisations introduce AI simply because it offers efficiency benefits, or should they first establish that it can be used responsibly?

Legal compliance establishes minimum standards. Ethical responsibility requires BrightHire to consider whether its decisions genuinely respect applicants' dignity, equality and opportunities.
- Short- and long-term social consequences?

**Your analysis (8–12 bullet points):**
- Short-term consequences:

Older applicants and career changers may continue to experience unfair employment disadvantages.

Suspending the AI system could increase HR workloads and recruitment costs.

Applicants may lose confidence in BrightHire's recruitment process.

HR employees may need additional training to identify and challenge algorithmic bias.

Long-term consequences:

Continued biased recruitment could reinforce age discrimination and social inequality.

Graduates from less prestigious universities may experience reduced employment opportunities.

Responsible AI improvements could encourage greater diversity in the technology workforce.

Transparent recruitment practices could improve public confidence in AI.

Organisations that fail to address algorithmic discrimination may face legal disputes and reputational damage.
- 

## 6) Recommendation (4–6 bullets)
Each bullet should name the issue and the action, with brief justification.

- **R1 —**
-  R1 — Suspend the biased AI recruitment system: Temporarily stop automated candidate ranking and rejection because the current model has demonstrated discriminatory outcomes affecting older applicants and graduates from certain universities. This prevents further potential unfair treatment while the system is investigated. 
- **R2 —**
- R2 — Introduce meaningful human oversight: Require trained HR staff to independently review applications and challenge AI-generated recommendations. This ensures that recruitment decisions consider individual skills, experience and potential rather than relying entirely on algorithmic scores.
- **R3 —**
- R3 — Retrain and redesign the AI model: Use more representative training data, remove unjustified university-prestige preferences and review age-related indicators. This addresses historical bias and helps ensure that candidates are assessed using relevant job-related criteria.
- **R4 —**
- R4 — Adopt skills-based recruitment: Introduce structured technical assessments, consistent interview questions and transferable-skills evaluations. This provides fairer opportunities for career changers, older applicants and graduates from different educational backgrounds.
-  **R5 —**
-  R5 — Improve transparency and accountability: Inform applicants when AI is used, explain its role in recruitment and provide an accessible process for requesting human reviews. Assign responsibility to HR management and the technical vendor for monitoring outcomes.
-  **R6 —** 
R6 — Establish continuous independent auditing: Conduct regular fairness assessments, monitor selection rates across relevant demographic groups and investigate unexplained disparities. This helps BrightHire identify emerging discrimination and maintain legal and ethical standards.
## 7) Implementation Notes (optional, ≤120 words)
- - Risk: Increased recruitment costs and HR workloads following suspension.
Mitigation: Introduce a temporary manual assessment process and allocate additional HR resources.

- Risk: Bias remains in the redesigned model.
Mitigation: Use independent testing and representative datasets before deployment.

- Risk: Recruiters continue relying too heavily on AI.
Mitigation: Provide training and require documented human assessments.

- Monitoring: Conduct quarterly fairness audits, review applicant complaints and monitor recruitment outcomes. Only reintroduce automated ranking after independent assurance that identified problems have been addressed.

## 8) Team Reflection (≤120 words)
Our collaboration helped us examine the BrightHire case from different perspectives, including legal compliance, ethical responsibility, technical limitations and wider social consequences. Comparing the four possible approaches helped us recognise the trade-off between recruitment efficiency and fairness. We also identified the importance of human oversight and professional accountability when implementing AI systems. However, our collaboration could improve through more structured task allocation, earlier agreement on research sources and more frequent communication. In future projects, we would establish clearer responsibilities and review each other's findings earlier to ensure consistency, accuracy and stronger evidence-based recommendations.

### References
Equality Act 2010 – UK Government 

UK GDPR – Article 22: Automated Individual Decision-Making 

Information Commissioner's Office – AI and Data Protection 

UK Government – Responsible AI in Recruitment 

ACM Code of Ethics and Professional Conduct 

IEEE Code of Ethics 

Essop and Others v Home Office [2017] UKSC 27 

EEOC – iTutorGroup Discriminatory Hiring Settlement 

Fabris et al. – Fairness and Bias in Algorithmic Hiring: A Multidisciplinary Survey 



