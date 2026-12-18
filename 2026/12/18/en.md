# Latent-Brief | 2026-12-18

Morning edition · 08:00 KST

[한국어](ko.md) · [Archive](../../../README.md) · [Previous issue](../17/en.md)

## 3-minute brief

1. **OpenAI targets AI security training for 1,000 people in South Korea in 2027** — The plan covers students and job seekers as well as working security professionals.
2. **Google limits Gemini Titanium access to approved security partners** — The model is available through an additional vetting tier, not a general release.
3. **KT expands safety assessments to agentic and physical AI** — Its new report classifies 592 specific risks across general-purpose, agentic and physical AI.
4. **Four U.S. states sue to seek independent oversight of high-risk AI** — The attorneys general seek a pause in training and releasing certain high-risk models. The court has not ordered one.
5. **Separate incidents expose data at Woori Bank and Standard Chartered Korea** — Woori's incident involved 14,175 records; Standard Chartered Korea's involved 236 customers.
6. **AI tutoring service QANDA confirms exposure of 9,490 members' data** — The data varied by member and included some AI tutor conversations.
7. **Barracuda email security flaw confirmed exploited in the wild** — CISA added CVE-2026-151754 to its catalog of known exploited vulnerabilities.
8. **ECB raises deposit rate to 2.75%; Bank of England holds at 4%** — The two central banks took different paths on the same day; the British vote was 5–4.
9. **European Commission fines TikTok €1.91 billion** — Regulators found TikTok had failed to address risks from features that prolong use. TikTok says it will appeal.
10. **EU leaders back a further step in Ukraine and Moldova's accession talks** — Leaders backed opening the remaining negotiating areas by year-end and agreed to revisit Ukraine's funding needs at the next meeting.
11. **South Korea and Peru agree to expand shipbuilding and critical minerals ties** — The Lima summit produced 15 cooperation documents and plans to revive high-level trade and investment talks.

## Full coverage

### AI

#### 1. OpenAI targets AI security training for 1,000 people in South Korea in 2027

OpenAI announced its Korea Cyber Action Plan 2.0 in Seoul on Dec. 17. It plans to offer practical AI-assisted defense training to security professionals, developers and IT staff at organizations including financial institutions. Its target is to train 1,000 people in 2027, including students and job seekers.

Chief Strategy Officer Jason Kwon said that after the Korean government adopted Daybreak, some affected companies were notified within a week of a vulnerability being found. In some cases the process had previously taken up to a month, he said. The company did not report a one-week average across all cases.

Sources: [연합뉴스 / Yonhap, 12/17](https://www.yna.co.kr/view/AKR20261217063051017)

#### 2. Google limits Gemini Titanium access to approved security partners

Google announced Gemini Titanium on Dec. 16 in the U.S., and its Korean office published the local announcement on Dec. 17. Access is limited to Beacon, a tier of Google's existing Fairwind program that requires additional vetting and security controls.

Google said the model can help detect and patch vulnerabilities and investigate security alerts. In Google's own simulation of corporate incident investigations, Titanium used 16% fewer tool calls than Gemini 4 Neon. That is a result from a simulated environment, not a measured improvement across real deployments.

Sources: [Google Korea, 12/17](https://blog.google/intl/ko-kr/company-news/technology/gemini-titanium-frontier-cyber-defense-kr/) · [Google, 12/16](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

#### 3. KT expands safety assessments to agentic and physical AI

In announcing its 2026 responsible AI report on Dec. 17, KT said its assessments now cover systems that act autonomously and systems that operate in physical environments. The company reorganized its risk inventory across general-purpose, agentic and physical AI, identifying 55 categories and 592 specific risks. It also built an internal platform that automates tasks from preparing evaluation data to generating reports.

KT said 49 of the 57 model and agent safety evaluations it conducted through Nov. 30 involved agents. That is not a count of passes. For the My KT app, it looked beyond the final reply to check whether the assistant would try to act on an improper payment request or turn down legitimate requests unnecessarily.

For 2027, KT highlighted agent identity and permissions, privacy in long-term memory, and the safety of systems operating in physical environments. The risk count describes what KT plans to assess, not how well any individual product performed.

Sources: [KT report (Korean), pp. 5, 13 and 20](https://ax.kt.com/api/v1/files/insight-attachment/e3a4e06c-dc99-444d-ae2f-625f44267219.pdf?download=2026_RAI_Report_ko.pdf) · [Bloter, 12/17](https://www.bloter.net/news/articleView.html?idxno=681737) · [KT, 12/17](https://kode.kt.com/blog/article/19253) · [뉴시스 / Newsis, 12/17](https://nwww.newsis.com/view/NISX20261217_0003912508)

#### 4. Four U.S. states sue to seek independent oversight of high-risk AI

The attorneys general of Rhode Island, Kentucky, New Mexico and New Hampshire filed suit in federal court in Rhode Island on Dec. 16. Defendants include entities associated with OpenAI, Anthropic, Google, Meta and SpaceX, as well as China's Alibaba, DeepSeek, Moonshot AI and Z.ai.

The states asked for independent safety oversight and for training and release of certain high-risk models to stop until the companies demonstrate adequate safeguards. The Rhode Island attorney general's office said the suit seeks neither monetary penalties nor restrictions on commonly used commercial AI. The complaint's descriptions of risk are allegations, not findings by the court.

Sources: [Rhode Island Attorney General, 12/16](https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent) · [CBS News, 12/16](https://www.cbsnews.com/news/states-sue-ai-companies-high-risk-ai-openai-anthropic-google/)

### Cybersecurity

#### 5. Separate incidents expose data at Woori Bank and Standard Chartered Korea

Woori Bank's incident, reported Dec. 17, affected a system for applications to a partner service. Of the 14,175 exposed records, 13,437 related to staff and 738 to applicants. Yonhap reported that the records included names, user IDs, phone numbers and email addresses, but no resident registration numbers or financial information. Woori said it shut the application system and began checking other externally accessible systems.

Standard Chartered Korea said on Dec. 17 that unauthorized queries on Dec. 13 exposed online banking user numbers and deposit account numbers of 236 customers. The bank shut down the affected service when it discovered the incident on Dec. 14. At the time of its disclosure, it had found no evidence that the data had been used for external financial transactions.

Sources: [연합뉴스 / Yonhap, 12/17](https://www.yna.co.kr/view/AKR20261217100152002) · [경향신문 / Kyunghyang Shinmun, 12/17](https://www.khan.co.kr/article/202612171416001)

#### 6. AI tutoring service QANDA confirms exposure of 9,490 members' data

Operator Mathpresso said on Dec. 17 that an outsider had accessed personal data belonging to 9,490 members between Dec. 5 and 14. What was exposed varied by member and included contact details, school and grade information, and some AI tutor conversations. The notice also identified groups beyond the confirmed members whose data may have been affected.

The company began sending individual notices by email, text and in-app notification on Dec. 17, identifying which information was exposed for each affected member.

Sources: [매스프레소 공지 / Mathpresso notice, 12/17](https://mathpresso.com/ko) · [데일리시큐 / Dailysecu, 12/17](https://www.dailysecu.com/news/articleView.html?idxno=210314)

#### 7. Barracuda email security flaw confirmed exploited in the wild

The Canadian Centre for Cyber Security said on Dec. 17 that Barracuda had confirmed real-world exploitation of CVE-2026-151754 in its Email Security Gateway. The U.S. Cybersecurity and Infrastructure Security Agency added the flaw to its known exploited vulnerabilities catalog the same day. Versions before 9.4.0.033 are affected, and the Canadian centre advised administrators to apply the manufacturer's update.

Sources: [Canadian Centre for Cyber Security, 12/17](https://www.cyber.gc.ca/en/alerts-advisories/barracuda-security-advisory-av26-1275)

### World affairs · Politics and economy

#### 8. ECB raises deposit rate to 2.75%; Bank of England holds at 4%

The European Central Bank raised its deposit rate from 2.50% to 2.75% on Dec. 17. Eurosystem staff projected 3.1% inflation for 2027. They revised the inflation path up from September, mainly because persistently higher energy prices were feeding through to other prices. The ECB said it had not committed to a path for subsequent decisions.

The Bank of England kept Bank Rate at 4% the same day. Five policymakers voted to hold and four favored a quarter-point rise. U.K. inflation was 3.6% in November, and the bank's next decision is due on Feb. 4, 2027.

Sources: [ECB, 12/17](https://www.ecb.europa.eu/press/press_conference/monetary-policy-statement/2026/html/ecb.is261217~6ec8abb070.en.html) · [Bank of England, 12/17](https://www.bankofengland.co.uk/monetary-policy-summary-and-minutes/2026/december-2026)

#### 9. European Commission fines TikTok €1.91 billion

The European Commission fined TikTok €1.91 billion on Dec. 17 under the Digital Services Act. It found that the company had not adequately assessed or mitigated the risks that features such as infinite scrolling and autoplay pose, particularly to minors and vulnerable adults.

The Commission opened formal proceedings in February 2024 and issued preliminary findings in February 2026. TikTok has until the end of May 2027 to submit a corrective plan. The company disagreed with the ruling and said it would appeal in the EU courts. Separate proceedings involving issues such as recommendations and the protection of minors' accounts were not resolved by this decision.

Sources: [European Commission, 12/17](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2854) · [Associated Press, 12/17](https://apnews.com/article/8a224c67496fa130378b600b42e48e3f)

#### 10. EU leaders back a further step in Ukraine and Moldova's accession talks

Meeting in Brussels on Dec. 16, EU leaders backed opening the remaining areas of membership negotiations with Ukraine and Moldova by the end of the year. European Council President António Costa's published remarks and Reuters reporting followed on Dec. 17. Opening more negotiations would not grant either country membership or set an accession date.

The leaders also welcomed recent disbursements from an existing €90 billion support loan for Ukraine. They agreed to return to Ukraine's further financing needs at the next meeting.

Sources: [European Council meeting, 12/16](https://www.consilium.europa.eu/en/meetings/european-council/2026/12/16/) · [Reuters, 12/17](https://www.reuters.com/world/eu-leaders-agree-ukraine-can-take-further-step-membership-bid-2026-12-17/)

#### 11. South Korea and Peru agree to expand shipbuilding and critical minerals ties

Presidents Lee Jae Myung and Keiko Fujimori held their first summit in Lima on Dec. 17. According to Yonhap's coverage published early on Dec. 18 in Korea, the two sides adopted 15 cooperation documents. The shipbuilding agenda covers sharing technical expertise, training workers and working together on merchant ships. Seoul and Lima also plan to identify projects involving critical minerals such as copper and zinc, and revive high-level talks on trade and investment.

South Korea agreed to share its AI-based weather forecasting technology and experience to help Peru prepare for El Niño. Fujimori said the two countries had agreed to draw up a roadmap by 2027 to strengthen their comprehensive strategic partnership.

Sources: [연합뉴스 한국어, 12/18 KST](https://www.yna.co.kr/amp/view/AKR20261218001500001) · [Yonhap English, 12/18 KST](https://en.yna.co.kr/view/AEN20261218000253315)
