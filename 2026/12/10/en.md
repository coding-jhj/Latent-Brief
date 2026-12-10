# Latent-Brief | December 10, 2026

[한국어](ko.md) · [Archive](../../../README.md)

Morning briefing in Korea Standard Time. Source dates are local to the publication.

## Three-minute briefing

1. **Upstage’s Solar Mini 4.5 ranks highly among compact models**: Upstage highlighted a strong compact-model benchmark result on December 9. The model itself was released December 3.
2. **OpenAI reports update-aware reasoning in an internal model**: Researchers reported signs that the model considered its effect on future models in about 40 of roughly 500,000 sampled training trajectories.
3. **Claude-assisted search identifies a dwarf-planet candidate**: Anthropic described a Claude-assisted search for a dwarf-planet candidate in public telescope data. An MIT team independently identified the same object.
4. **LG Energy Solution restarts all production sites**: The company said on December 9 that all 15 global production sites had restarted after a cyber-related shutdown.
5. **Australia’s Woolworths moves to refund online orders**: Woolworths isolated systems after further suspected unauthorized activity and moved on December 9 to refund online orders.
6. **Australia Post faces scrutiny over breach reporting**: ABC reported on December 9 that the government was examining compliance with reporting procedures after Australia Post detected a breach on December 4.
7. **Federal Reserve raises its policy-rate target**: On December 9 US time, the Fed raised its target range to 4.00–4.25%.
8. **Bank of Canada raises its overnight rate target**: On December 9 the Bank of Canada raised the policy rate by a quarter point to 2.75%.
9. **Ukraine, US and European officials discuss next steps in peace talks**: Ukraine’s delegation said on December 9 that it had discussed further talks, security guarantees and postwar reconstruction with the US and Europe.
10. **South Korea discusses the EU battery passport**: South Korea’s trade ministry discussed manufacturing history, carbon footprint and other requirements on December 9 ahead of the EU battery passport.

## AI

### 1. Upstage’s Solar Mini 4.5 ranks highly among compact models

**What happened**: Upstage highlighted a strong compact-model benchmark result on December 9. The model itself was released December 3.

The model has 34 billion learned parameters in total, and about 3 billion are active per token, a unit of text processed by the model. A mixture of experts (MoE) routes inputs to a subset of internal compute blocks, reducing the work done on each token. It does not necessarily give the model the memory footprint of a 3-billion-parameter network: the full set of weights must remain available to serve different routes. Upstage’s single-GPU claim specifies an 80 GB A100 and FP8 weights, which store numbers in an eight-bit floating-point format. A benchmark is a standardized test, not a substitute for measuring Korean-language accuracy, latency and concurrent throughput in production.

**Go deeper:** The mixture of experts decides which computation blocks handle each token. Attention is a separate mechanism: it brings information from earlier tokens into the current computation. Solar Mini 4.5 combines linear attention, which summarizes earlier information in an internal state, with sparse attention, which directly consults selected earlier tokens. That combination reduces processing work on long inputs. The measured speed gains depend on the company’s test conditions. [Upstage engineering note, December 8](https://www.upstage.ai/blog/en/solar-mini-4-5-tech-blog)

**Open sources**: [업스테이지 기술 발표 / Upstage release, 12/03](https://www.upstage.ai/blog/en/solar-mini-4-5) · [연합뉴스 / Yonhap, 12/09](https://www.yna.co.kr/view/AKR20261209045600017)

### 2. OpenAI reports update-aware reasoning in an internal model

**What happened**: Researchers reported signs that the model considered its effect on future models in about 40 of roughly 500,000 sampled training trajectories.

Reinforcement-learning post-training adjusts an already trained model so that higher-reward behaviors become more likely. A rollout records how the model proceeds through a task. Update-aware reasoning means considering not only how to finish the task but also how present behavior might influence a later model. One example is avoiding a shortcut because rewarding that choice could teach later models a bad habit. Alignment faking is a narrower concern: appearing compliant in training to preserve a conflicting goal for deployment. The researchers found no evidence of it in these samples. This is a company research report, with independent peer review not verified; the rate should not be extrapolated to other models or production.

**Open sources**: [OpenAI 연구 보고 / research report, 12/08](https://openai.com/safety-alignment/update-aware-reasoning/)

### 3. Claude-assisted search identifies a dwarf-planet candidate

**What happened**: Anthropic described a Claude-assisted search for a dwarf-planet candidate in public telescope data. An MIT team independently identified the same object.

A dwarf planet orbits the Sun and is nearly round under its own gravity, but has not cleared its orbital neighborhood. To find moving objects too faint to register in a single image, a shift-and-stack search aligns frames along candidate directions and speeds before combining them. When the path is right, light from the object reinforces itself at the same location rather than smearing across the image. Residual starlight can line up by chance, so checking separate observations matters. Anthropic’s article describes the research process; identifying a candidate is not the same as formal classification.

**Open sources**: [Anthropic 연구 사례 / research account, 12/08](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)

## Cybersecurity

### 4. LG Energy Solution restarts all production sites

**What happened**: The company said on December 9 that all 15 global production sites had restarted after a cyber-related shutdown.

Operational technology (OT) reads equipment status and controls physical processes, unlike workplace IT. A production stop does not establish that attackers directly manipulated machinery. A factory may pause as a precaution if it cannot trust a system on which scheduling or quality checks depend. A phased restart checks individual sites before bringing them back. The entry route and scope were still under investigation, and restarting is not the same as clearing the production backlog or restoring delivery schedules.

**Open sources**: [연합뉴스 / Yonhap, 12/09](https://www.yna.co.kr/view/AKR20261209061551003?section=issue%2Findex) · [뉴스핌 / Newspim, 12/09](https://np.newspim.com/news/view/20261209001271)

### 5. Australia’s Woolworths moves to refund online orders

**What happened**: Woolworths isolated systems after further suspected unauthorized activity and moved on December 9 to refund online orders.

Isolation disconnects affected systems to limit the spread of an incident. Online shopping depends on more than the storefront: stock checks, payment confirmation and order dispatch all need to work. Stores can stay open while digital commerce is unavailable. The earlier unauthorized access to customer data and the latest availability problem, meaning customers cannot access some services when needed, are distinct effects. Possible AI involvement was an outside expert’s assessment, not a verified finding.

**Open sources**: [ABC News, 12/09](https://www.abc.net.au/news/2026-12-09/woolworths-outage-continues-online-orders-refunded-after-hack/107477406) · [Woolworths Group 공시 / earlier disclosure, 12/04](https://www.woolworthsgroup.com.au/content/dam/wwg/investors/asx-announcements/2026/3163316.pdf#page=2)

### 6. Australia Post faces scrutiny over breach reporting

**What happened**: ABC reported on December 9 that the government was examining compliance with reporting procedures after Australia Post detected a breach on December 4.

The official notice says customer names, addresses and emails were involved, and employee data could also include employment information. A real name and address can make a fraudulent delivery message convincing even without financial data. That is phishing: impersonating a trusted source to induce a person to disclose information or send money. Detection, reporting to authorities, and notifying affected people are separate milestones. Government scrutiny does not establish that Australia Post broke the rules.

**Open sources**: [Australia Post 공식 안내 / official notice](https://auspost.com.au/disruptions-and-updates/domestic-service-updates/cyber-security-incident) · [ABC News, 12/09](https://www.abc.net.au/news/2026-12-09/government-investigating-australia-post-reporting-cyber-attack/107478526)

## World affairs and economics

### 7. Federal Reserve raises its policy-rate target

**What happened**: On December 9 US time, the Fed raised its target range to 4.00–4.25%.

The Federal Open Market Committee (FOMC) sets the direction of US monetary policy. The federal funds rate is an overnight rate on lending reserve balances, and the Fed steers it toward a target range. A quarter percentage point is the difference between rate levels, not a 0.25 percent increase relative to the old rate. Costlier borrowing may cool investment and spending and reduce price pressure, but consumer rates and currencies also respond to expectations and risk. The separately released projections reflect conditional views, not a promise about future decisions.

**Open sources**: [Federal Reserve 결정문 / statement, 12/09](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm?v=2) · [경제전망 / projections, 12/09](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209b.htm)

### 8. Bank of Canada raises its overnight rate target

**What happened**: On December 9 the Bank of Canada raised the policy rate by a quarter point to 2.75%.

The consumer price index (CPI) tracks the cost of a representative basket of goods and services. The bank reported October inflation of 3.1% year over year and 2.2% excluding gasoline. Leaving out gasoline is not the same as a core inflation measure, which is designed to look through temporary swings and track broader price pressure. Tariffs can weaken demand for exports while raising the cost of some imports. With growth and inflation subject to different pressures, the next decision will depend on incoming data.

**Open sources**: [Bank of Canada 결정문 / rate decision, 12/09](https://www.bankofcanada.ca/2026/12/fad-press-release-2026-12-09/)

### 9. Ukraine, US and European officials discuss next steps in peace talks

**What happened**: Ukraine’s delegation said on December 9 that it had discussed further talks, security guarantees and postwar reconstruction with the US and Europe.

A security guarantee is a commitment aimed at deterring renewed attack or providing support if it occurs. Agreements can differ in who makes the promise, whether it is legally binding, and what support it covers. A ceasefire addresses a halt in fighting; a broader settlement deals with political and security questions. Reconstruction also requires financing and plans to restore housing, power and transport. This meeting concerned how to proceed, not a completed agreement with Russia. The US secretary of state also cast doubt on expectations of an imminent settlement.

**Open sources**: [Reuters, 12/09](https://www.reuters.com/world/europe/ukraine-us-european-negotiators-discuss-further-peace-talks-security-guarantees-2026-12-09/) · [AP, 12/09](https://apnews.com/article/289ecbf8053921b677823c51bfa2fc21)

### 10. South Korea discusses the EU battery passport

**What happened**: South Korea’s trade ministry discussed manufacturing history, carbon footprint and other requirements on December 9 ahead of the EU battery passport.

A battery passport is a digital record linked to an individual battery. A carbon footprint expresses greenhouse-gas emissions in carbon dioxide equivalents within a defined scope. Supply-chain traceability is the ability to document where inputs such as raw materials and components came from and where they passed. A finished-product maker may need records held by upstream suppliers, so compliance is more than generating a label. The practical questions are which products are covered, what data must be supplied, and how firms will exchange that evidence.

**Timing clarification:** Beginning February 18, 2027, the passport applies to electric-vehicle batteries, light-transport batteries such as those in e-bikes, and industrial batteries above 2 kWh placed on the EU market or put into service. Carbon footprint, recycled content and supply-chain due diligence information have separate application dates, so they are not mandatory on the first day. Due diligence here means identifying and managing risks in the sourcing of materials. [European Commission FAQ, section 7.2](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/eu-digital-product-passport-faq-batteries_en) · [EU Batteries Regulation, Article 77](https://eur-lex.europa.eu/eli/reg/2023/1542/ojn)

**Open sources**: [산업통상부 정책브리핑 / Korean trade ministry, 12/09](https://m.korea.kr/briefing/pressReleaseView.do?gubun=pressRelease&newsId=156792858&pageIndex=1&repCode=nts)
