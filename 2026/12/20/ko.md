# Latent-Brief | 2026-12-20

한국시간 08:00 아침판

[English](en.md) · [날짜별 아카이브](../../../README.md) · [이전 호](../19/ko.md)

## 3분 핵심 요약

1. **앤트로픽, 차기 오퍼스에서 사전학습 연구 지원 제한 예고** — 차기 모델부터 적용할 방침이다. 현재 모든 클로드 모델의 연구 기능이 중단된 것은 아니다.
2. **구글, 대량 작업용 ‘제미나이 헬륨’ 공개** — API 가격은 100만 토큰당 입력 1.50달러, 출력 7.50달러다.
3. **오픈AI 내부 조사: 연구자가 코덱스의 중요 결정을 맞힌 비율 51%** — 실험 설계를 맡긴 연구자에게 실제로 에이전트가 무엇을 했는지 물었다.
4. **한컴위드 이메일 백업 서버에서 개인정보 2만5,903건 유출** — 홈페이지에서도 별도로 158건이 유출됐다. 건수와 피해 인원은 같은 수치가 아니다.
5. **호주 Kmart·Aldi, 별개 보안 사고 공개** — Kmart는 주문 관련 고객 정보가 노출됐다고 밝혔다. Aldi는 고객 데이터에 영향이 없었다고 했다.
6. **싱가포르 Seedly, 옛 지출관리 기능의 금융 정보 노출** — 일부 이용자의 잔액·거래 내역 등이 노출됐다. 피해 인원은 공개되지 않았다.
7. **한미 정상회담 후속: 조선 협력 속도 내고 무역 문제 계속 협의** — 청와대가 회담 결과를 설명했다. 무역수지와 주둔 비용 문제에서 새 합의가 발표된 것은 아니다.
8. **대만, 미국 수출통제 명단에 오른 자국 업체 조사 방침** — 대만 경제부는 수출 자료를 검토하고 업체를 방문할 계획이다.
9. **젤렌스키, 연말연시 휴전을 1월 8일 이후로 연장 제안** — 기존의 한시적 휴전과 달리 추가 연장에 대한 합의는 발표되지 않았다.
10. **콜롬비아 의회, 수정된 세제 개편안 양원 통과** — 대기업에 한시적으로 소득세를 추가 부과하는 안이 담겼다. 양원 문안 조정이 남아 있다.

## 뉴스 상세

### AI

#### 1. 앤트로픽, 차기 오퍼스에서 사전학습 연구 지원 제한 예고

앤트로픽은 미국 현지 18일 차기 클로드 오퍼스가 대규모 언어 모델의 사전학습 데이터, 토크나이저, 아키텍처, 최적화 방식과 규모 확장에 관한 연구 요청에 답하지 않도록 제한하겠다고 밝혔다. 모델 크기와 관계없이 적용되지만 강화학습 연구 대부분은 차기 모델의 차단 대상에 포함되지 않는다.

회사는 같은 연산 자원으로 더 강력한 모델을 훈련할 수 있게 하는 개선이 급속히 확산될 수 있다는 점을 이유로 들었다. 정상적인 연구 요청도 일부 제한될 수 있다고 인정했다. 로이터는 19일 이 조치를 보도했다.

출처: [Anthropic, 12/18](https://www.anthropic.com/news/expanding-safeguards-ai-research) · [Reuters, 12/19](https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/)

#### 2. 구글, 대량 작업용 ‘제미나이 헬륨’ 공개

구글은 18일 제미나이 4 하이드로젠의 후속 모델인 제미나이 헬륨을 발표했다. 여러 코딩 작업을 병렬로 처리하거나 문서와 영상을 반복적으로 분석하는 작업을 겨냥했다. 구글은 제미나이 앱과 API, AI 스튜디오 등에 순차적으로 제공한다고 밝혔다.

구글은 기본 설정에서 헬륨이 자사 평가 기준으로 하이드로젠의 가장 높은 지능 점수와 같은 점수를 내면서 출력 토큰을 40% 넘게 적게 사용했다고 밝혔다. 이 수치는 특정 평가 조건의 비교이며, 모든 작업의 비용이나 응답 속도가 그만큼 개선된다는 뜻은 아니다.

출처: [Google, 12/18](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Google Cloud developer guide, 12/18](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)

#### 3. 오픈AI 내부 조사: 연구자가 코덱스의 중요 결정을 맞힌 비율 51%

오픈AI가 18일 발표한 내부 조사에서 연구자들은 최근 코덱스 세션의 실험 설계 결정 중 자신이 가장 중요하다고 평가한 항목에서 객관식 정답률은 51%였다. 무작위 선택 기준은 33%였다. 평가한 것은 연구자가 에이전트의 선택을 알아맞혔는지이지, 그 선택 자체가 옳았는지가 아니다.

회사 집계에서 대량 반복 작업을 제외하면 코덱스가 내린 연구 설계 결정 수는 4월부터 11월 사이 16배, 해당 사용량은 8배 늘었다. 조사는 오픈AI 내부 업무를 대상으로 했으며 51%를 전체 코덱스 이용자나 다른 에이전트에 적용할 근거는 아니다.

출처: [OpenAI research, 12/18](https://openai.com/index/human-oversight-of-ai-research/)

### 사이버보안

#### 4. 한컴위드 이메일 백업 서버에서 개인정보 2만5,903건 유출

19일 보도에 따르면 한컴위드는 사용하지 않던 외부 이메일 백업 서버와 홈페이지 서버에서 각각 개인정보 유출을 확인했다. 이메일 백업 서버에서 처음 확인한 831건은 추가 분석 후 2만5,903건으로 늘었다. 홈페이지에서는 제품 문의 관련 정보 158건이 따로 확인됐다.

회사는 12월 10일 유출을 확인하고 18일 고객에게 개별 통지했다. 통지에서 밝힌 피해 인원은 2만5,072명으로, 두 서버의 기록 건수를 합산한 값과 다르다. 이름·연락처·소속 등 노출 항목은 사람마다 다르며, 회사는 관련 서버를 격리하고 관계기관에 신고했다고 밝혔다.

출처: [데일리시큐 / Dailysecu, 12/19](https://www.dailysecu.com/news/articleView.html?idxno=210358) · [보안뉴스 / Boannews, 12/19](https://www.boannews.com/news/articleView.html?idxno=148112)

#### 5. 호주 Kmart·Aldi, 별개 보안 사고 공개

로이터는 19일 호주 소매업체 Kmart와 Aldi가 별개의 사이버 사고를 공개했다고 보도했다. Kmart는 외부 마케팅 업체 Yotpo에 보관된 이름·이메일·주문번호·구매 상품 정보에 제3자가 무단 접근했다고 밝혔다. 전화번호·주소·비밀번호·결제 정보는 해당하지 않는다고 덧붙였다.

Yotpo는 10일 관련 주장을 인지했고 14일 외부 보안 전문가로부터 무단 접근이 차단됐다는 판단을 받았다고 밝혔다. Aldi는 일부 내부 애플리케이션과 공급업체 시스템이 영향을 받았지만 고객 데이터나 공급망 운영은 영향받지 않았다고 설명했다.

출처: [Reuters, 12/19](https://www.reuters.com/legal/litigation/australian-retailer-kmart-apologises-after-customers-hit-cyberattack-2026-12-19/)

#### 6. 싱가포르 Seedly, 옛 지출관리 기능의 금융 정보 노출

싱가포르 개인금융 서비스 Seedly는 15일 이용자 데이터에 대한 무단 접근을 발견하고 당일 차단 조치를 취했다고 밝혔다. 이름과 연락처 외에도, 은행이나 보험 계정을 연결하던 옛 지출관리 기능을 이용한 일부 회원의 잔액과 거래 기록 등 금융 정보가 노출됐다.

CNA의 19일 보도에 따르면 회사는 싱가포르 개인정보보호위원회에 알리고 해당 이용자들에게 개별 통지 중이다. 비밀번호가 열람됐다는 증거는 발견하지 못했다고 밝혔고, 피해 인원은 공개하지 않았다.

출처: [Seedly statement](https://seedly.sg/posts/statement-from-seedly-on-a-cybersecurity-incident/) · [CNA, 12/19](https://www.channelnewsasia.com/singapore/seedly-data-breach-cyberattack-banking-finance-6726886)

### 세계 정세 · 정치·경제

#### 7. 한미 정상회담 후속: 조선 협력 속도 내고 무역 문제 계속 협의

19일 청와대는 미국 현지 18일 마러라고에서 열린 한미 정상회담 결과를 설명했다. 위성락 국가안보실장에 따르면 양국 정상은 조선 협력에서 구체적 성과를 내기 위한 작업에 속도를 내고, 지난해 경주 정상회담 합의의 후속 이행을 독려했다.

미국 측은 무역수지와 주한미군 주둔 비용을 거론했고, 양국은 무역수지 문제에 대한 협의를 이어가기로 했다. 청와대는 해당 사안에 대한 새 합의나 주한미군 배치 변경을 발표하지 않았다.

출처: [청와대 / Korean presidential office, 12/19 KST](https://www.president.go.kr/briefings/GZUcQ1U9) · [연합뉴스 / Yonhap, 12/19 KST](https://www.yna.co.kr/view/AKR20261219044800001)

#### 8. 대만, 미국 수출통제 명단에 오른 자국 업체 조사 방침

대만 경제부는 19일 미국의 새 수출통제 명단에 오른 대만 업체들의 수출 자료를 분석하고 현장 방문을 하겠다고 밝혔다. 미국 상무부가 추가한 전체 47개 대상에는 대만 기업 10곳과 개인 2명이 포함됐다고 로이터는 보도했다.

대만은 자국 무역 규정이 위반됐는지를 별도로 판단하겠다는 입장이다. 경제부는 명단에 오른 대만 측 대상 가운데 일부가 관련 사건으로 이미 기소됐다고 밝혔지만, 명단 등재가 모든 업체의 위반을 확정하는 것은 아니다.

출처: [Reuters, 12/19](https://www.reuters.com/world/asia-pacific/taiwan-investigate-companies-named-new-us-tech-blacklist-2026-12-19/) · [Reuters, U.S. announcement, 12/18](https://www.reuters.com/world/us-adds-47-entities-including-megaspeed-indonesia-trade-blacklist-2026-12-18/)

#### 9. 젤렌스키, 연말연시 휴전을 1월 8일 이후로 연장 제안

볼로디미르 젤렌스키 우크라이나 대통령은 18일 기자들에게 도널드 트럼프 미국 대통령과 연말연시 휴전을 1월 8일 이후까지 늘리는 방안을 논의했다고 말했다. 19일 후속 보도에 따르면 기존 휴전은 성탄절, 새해, 정교회 성탄절에 맞춘 세 구간으로 진행될 예정이다.

젤렌스키는 이 구간들이 장기 휴전으로 이어질 기회라고 봤지만, 1월 8일 이후 연장이나 구간 사이에도 중단 없이 휴전하는 방안에 러시아가 동의했다는 발표는 없었다.

출처: [Interfax-Ukraine, 12/18](https://en.interfax.com.ua/news/general/1254786-amp.html) · [The Guardian, 12/19](https://www.theguardian.com/world/2026/dec/19/ukraine-war-briefing-zelenskyy-says-upcoming-truces-with-russia-offer-good-chance-for-longer-ceasefire)

#### 10. 콜롬비아 의회, 수정된 세제 개편안 양원 통과

콜롬비아 의회가 현지 18일 밤 세제·재정 개편안을 통과시켰다고 로이터가 19일 보도했다. 상원은 53대 24, 하원은 102대 40으로 가결했다. 개편안에는 대기업에 한시적으로 소득세율 5%포인트를 추가 적용하고, 정부가 공공부문 인건비를 줄일 수 있게 하는 내용이 담겼다.

정부는 식품에 대한 세금 부과 등 일부 제안에 여당 측도 반대하자 원안보다 축소된 법안을 수용했다. 양원 위원회는 21일 승인 문안을 조정할 예정이며, 그 뒤 대통령 서명이 남아 있다.

출처: [Reuters, 12/19](https://www.reuters.com/world/americas/colombias-congress-passes-watered-down-tax-reform-bill-2026-12-19/) · [El País, 12/19](https://elpais.com/america-colombia/2026-12-19/la-camara-de-representantes-aprueba-la-reforma-tributaria-de-de-la-espriella-con-mas-declarantes-de-renta-y-un-impuesto-a-los-megarricos.html)
