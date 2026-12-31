# Korea AI Telecom

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Korea AI Telecom, operated by TeamLearners Inc., provides Korean 070 numbers, voice calls, SIP/WebRTC connectivity, SMS, MMS, and Kakao messaging through REST APIs, SDKs, and a streaming MCP. It offers trial and paid plans, webhook events, and AI agent integration for Korean telecom services.

**Areas:** Telecom · AI · Messaging · Voice · Korea

## Korea AI Telecom on APIs.io

Everything profiled for Korea AI Telecom is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/koreaaitel-com/](https://apis.io/providers/koreaaitel-com/)** — or go straight to one of the APIs or properties below.

### APIs (37)

- [Korea AI Telecom Agents API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-agents-api/) — 매니지드 AI 음성 에이전트와 지식 문서의 생성, 조회, 수정 및 삭제
- [Korea AI Telecom Assignment Links API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-assignmentlinks-api/) — 관리번호 발급 링크. 부가서비스 "관리번호 추가"가 활성화된 계정만 POST/DELETE가 가능합니다.
- [Korea AI Telecom Assignment Sessions API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-assignmentsessions-api/) — 일회용 고엔트로피 토큰으로 진행하는 최종이용자 관리번호 발급 세션. 발급 링크(`assignment-links`)의 토큰으로 호출하며 API 키는 쓰지 않습니다. 우리 발급 화면 대신 파트너 앱에서 가입 유형 선택·동의·본인인증·법인 서류 제출·발급 완료를 직접 진행할 때 씁니다.
- [Korea AI Telecom Billing API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-billing-api/) — 요금제 구독·결제 카드·해지(카드 정보 직접 입력)
- [Korea AI Telecom Blocked Callers API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-blockedcallers-api/) — 수신 통화 차단. 등록한 번호에서 이 계정의 번호로 걸려 오는 **수신 통화**를 받지 않고 거절합니다. 계정 단위 목록이며 번호는 완전 일치로만 대조합니다. 해제해도 항목은 이력으로 남습니다. 발신은 막지 않습니다 — 발신을 막는 명단은…
- [Korea AI Telecom Blocked Recipients API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-blockedrecipients-api/) — 수신거부(DNC) 명단. 광고 문자 하단의 080 무료수신거부, ARS의 "수신거부 9번", 상담 중 구두 요청 등으로 접수된 번호를 계정 단위로 관리합니다. 전화와 문자는 각각 따로 차단하고, 해제해도 항목은 이력으로 남습니다. 대상은 이 계정의 **발신**(전화·문자)이며…
- [Korea AI Telecom Call Batches API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-callbatches-api/) — 배치 발신(캠페인). 명단을 넣으면 동시통화 한도·분당 발신 속도·발신 가능 시간대를 지키며 순차적으로 발신합니다. 대상은 콜 플로우·매니지드 에이전트·VoiceML URL 중 하나입니다. 콘솔에서 신청하면 계정에 켜지고, 켜지지 않은 계정은 생성 시 403 입니다.
- [Korea AI Telecom Call Flows API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-callflows-api/) — 콜 플로우(결정적 ARS) 조회·생성·수정·삭제. 블럭을 조립해 만든 ARS/IVR로, 발신은 createCall의 CallFlowId, 착신은 번호 라우팅(routingType=callflow)으로 연결합니다. 콘솔 빌더와 **같은 그래프 포맷**을 주고받으므로 API로 만든…
- [Korea AI Telecom Calls API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-calls-api/) — 아웃바운드 전화 발신, 통화 조회 및 제어
- [Korea AI Telecom Certificates API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-certificates-api/) — 증명서 즉시 발급. 지금 종류는 통신서비스 이용증명원(`telecom_subscription`) 하나이며, 한국AI통신이 개통한 070·대표번호에 대해서만 발급합니다. 요청하면 그 자리에서 PDF 를 받고, 메일로도 보낼 수 있습니다.
- [Korea AI Telecom Contacts API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-contacts-api/) — 조직 연락처와 활동 타임라인
- [Korea AI Telecom Dictionaries API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-dictionaries-api/) — 통화 받아쓰기(전사) hotwords 사전. 조직/번호별로 도메인 용어의 '들리는 발음형'(term)을 등록해 인식을 교정하고, canonical 을 지정하면 전사 후 표기 치환(예 "케이티"→"KT")을 적용합니다. 번호에 사전을 부착하면 계정 기본 사전 대신 그 사전을 대체…
- [Korea AI Telecom Email Domains API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-emaildomains-api/) — 이메일 발신 도메인. 소유한 도메인을 등록하고, 받은 DNS 레코드(CNAME 3건)를 심어 소유를 증명하면 그 도메인으로 발신할 수 있게 됩니다. 등록만으로는 발신되지 않습니다 — DNS 설정 후 검증 API 를 호출해 `verified` 를 확인해야 합니다. 한 도메인은…
- [Korea AI Telecom Emails API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-emails-api/) — 이메일 발송. 검증된 발신 도메인의 주소로 메일을 보냅니다. 첨부는 URL 로 전달하며 우리가 서버에서 내려받아 붙입니다. ⚠️ 과금 단위는 "통"이 아니라 **수신자**입니다 — 한 통을 3명에게 보내면 3건입니다.
- [Korea AI Telecom Faxes API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-faxes-api/) — 팩스 받기와 보내기. 번호 설정에서 `faxEnabled` 를 켜면 전화와 팩스를 같은 번호로 받습니다. PDF 를 올려 팩스로 보낼 수도 있습니다. 결과는 조회 API 와 `fax.received`·`fax.sent`·`fax.failed` 웹훅으로 확인합니다. 받는 요금은…
- [Korea AI Telecom Kakao Brand Templates API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-kakaobrandtemplates-api/) — 연결된 채널에서 사용할 수 있는 브랜드 메시지 템플릿을 조회합니다. 응답의 `id`는 브랜드 메시지 발송 요청의 `Brand.TemplateId`에 사용하는 한국AI통신 리소스 ID입니다.
- [Korea AI Telecom Kakao Channels API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-kakaochannels-api/) — 카카오 비즈니스 채널 연결. 담당자 휴대전화로 받은 인증번호로 채널 소유를 증명해 계정에 연결하고, 연결 상태를 조회합니다. 인증번호는 담당자 휴대전화로만 전달되며 API 응답에 실리지 않습니다. 채널 목록이 반환하는 한국AI통신 리소스 ID를 상세 조회·연결 해제·알림톡 발송에…
- [Korea AI Telecom Kakao Templates API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-kakaotemplates-api/) — 알림톡 템플릿 조회·작성과 검수 요청. 템플릿은 작성 상태(`PENDING`)로 만들어지고, 검수를 요청해 승인(`APPROVED`)되어야 발송할 수 있습니다. 검수 결과는 통지되지 않으므로 조회해서 확인합니다. 응답의 `id`는 알림톡 발송 요청의…
- [Korea AI Telecom Messages API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-messages-api/) — SMS/LMS/MMS 문자와 카카오 알림톡·브랜드 메시지 발송 및 조회
- [Korea AI Telecom Mobile Gateways API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-mobilegateways-api/) — BT 휴대폰(chan_mobile) 게이트웨이 박스를 WireGuard 터널로 한국AI통신 SIP 에 붙이는 셀프 온보딩. 콘솔에서 1회용 enroll 토큰을 발급하고, 박스가 그 토큰으로 콜홈해 터널 IP 를 자동 할당받는다.
- [Korea AI Telecom Numbers API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-numbers-api/) — 전화번호 발급, 조회 및 반납
- [Korea AI Telecom Partner Plans API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-partnerplans-api/) — 관리번호 요금제. 한국AI통신이 정한 요금제로 최종이용자가 한국AI통신에 직접 선불 충전해 씁니다. 한국AI통신이 켠 계정만 발급 링크에 붙일 수 있습니다.
- [Korea AI Telecom Presentation Links API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-presentationlinks-api/) — 관리번호 최종이용자의 발신번호 표기 신청 링크
- [Korea AI Telecom Presentation Numbers API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-presentationnumbers-api/) — 전화 발신 표시 번호. 070 번호로 건 전화의 받는 화면에 유선번호·대표번호를 표시합니다. 고객 번호는 서류를 내고 한국AI통신의 심사를 받으며, 070 연결은 `PUT /numbers/{number}` 로 합니다. 문자 발신번호와는 별개입니다.
- [Korea AI Telecom Presentation Sessions API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-presentationsessions-api/) — 최종이용자 표기 신청 페이지 전용 세션
- [Korea AI Telecom Ringback Audios API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-ringbackaudios-api/) — 연결음 음원 보관함. 연결음은 전화를 받기 전 발신자에게 들리는 소리입니다. 음원 파일(mp3·wav·m4a)을 올려 보관하고, 번호 설정(`PUT /v1/accounts/{accountId}/numbers/{number}` 의 `ringback`)에서 번호마다 시그니처…
- [Korea AI Telecom Sender Numbers API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-sendernumbers-api/) — 문자 발신번호. 문자는 등록해 승인된 발신번호로만 보낼 수 있습니다. 한국AI통신에서 개통한 070번호·대표번호는 등록 즉시 승인되며, 명의별 회선 수 한도 안에서만 등록됩니다.
- [Korea AI Telecom Sip Trunks API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-siptrunks-api/) — BYOC SIP 트렁크 관리. PSTN 인바운드를 외부 PBX로 전달(origination)하기 위한 엔드포인트와 라우트(다이얼 타겟). sip_trunk 애드온이 활성화된 계정만 변경(POST/PUT/DELETE)이 가능합니다.
- [Korea AI Telecom Topup Sessions API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-topupsessions-api/) — 관리번호 요금제 최종이용자 충전 링크. 계정 없이 토큰으로 열고, 잔액·내역·환불은 명의자 본인인증을 통과한 기기만 씁니다.
- [Korea AI Telecom Usage API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-usage-api/) — 사용량 집계 조회. 통화 목록을 직접 합산하는 것과 달리 사후 정정과 청구 주기 경계가 반영된 확정값을 돌려줍니다. 관리번호 파트너는 groupBy=linkId 로 최종이용자별 사용량을 분리해 정산에 씁니다.
- [Korea AI Telecom Verifications API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-verifications-api/) — 본인인증(코드 방식). 인증 한 건을 만들고 코드를 대조합니다 — `생성 → 대조 → 결과` 하나로 끝나며, 코드 생성·만료·시도 제한·한도는 우리가 관리합니다. **v2 경로입니다.** 계정 ID 가 경로에 없고 API 키가 계정을 정하며, 요청·응답 필드는 모두…
- [Korea AI Telecom Voice Devices API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-voicedevices-api/) — iOS·Android 음성 SDK의 푸시 발송 자격과 설치별 착신 등록. 앱 서버에서 계정의 전체 권한 API 키로 호출합니다.
- [Korea AI Telecom Voice Passes API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-voicepasses-api/) — 통화 이용권. 한국AI통신 앱에서 070 번호와 통화 시간을 쓸 수 있는 코드를 사서 고객에게 나눠 줍니다. 구매, 코드 받기, 등록 여부 확인, 등록 전 코드 취소를 할 수 있고, 등록되면 `voice_pass_code.redeemed` 웹훅으로 알립니다.
- [Korea AI Telecom Webhooks API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-webhooks-api/) — 이벤트 기반 Webhook 관리
- [Korea AI Telecom Web RTC API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-webrtc-api/) — 브라우저(WebRTC) / SIP 단말이 한국AI통신 게이트웨이에 등록·발신하기 위한 단기 토큰과 ICE/TURN 서버 정보. 영구 SipCredential 1개로부터 짧은 TTL(최대 24시간) JWT 토큰을 발급해서 클라이언트에 전달하는 패턴.
- [Korea AI Telecom Add Ons API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-add-ons-api/) — 부가서비스 켜기·끄기. SIP 트렁크 연결·통화 녹음·통화 받아쓰기·통화 요약·자동응답 감지(AMD)의 상태와 요금을 조회하고 켜거나 끕니다.
- [Korea AI Telecom API Keys API](https://apis.io/apis/koreaaitel-com/koreaaitel-com-api-keys-api/) — API 키 조회와 폐기. 키 원문은 조회할 수 없습니다. 발급은 콘솔에서 휴대전화 인증번호를 확인한 뒤 진행합니다.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Koreaaitel Com Webhooks](https://apis.io/asyncapis/koreaaitel-com/koreaaitel-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Korea AI Telecom Agentic Access](https://apis.io/agentic-access/koreaaitel-com/koreaaitel-com-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [AgentConfigurationInput](https://apis.io/schemas/koreaaitel-com/koreaaitel-com-agent-configuration-input/)
- [CallResponse](https://apis.io/schemas/koreaaitel-com/koreaaitel-com-call-response/)
- [EmailDomain](https://apis.io/schemas/koreaaitel-com/koreaaitel-com-email-domain/)
- [EmailResponse](https://apis.io/schemas/koreaaitel-com/koreaaitel-com-email-response/)
- [NumberResponse](https://apis.io/schemas/koreaaitel-com/koreaaitel-com-number-response/)
- [UsageResponse](https://apis.io/schemas/koreaaitel-com/koreaaitel-com-usage-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Koreaaitel Com Context](https://apis.io/jsonld/koreaaitel-com/koreaaitel-com-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Korea AI Telecom API Rules](https://apis.io/rules/koreaaitel-com/koreaaitel-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Korea AI Telecom Authentication](https://apis.io/security/koreaaitel-com/koreaaitel-com-authentication/)
- [Korea AI Telecom Domain Security](https://apis.io/security/koreaaitel-com/koreaaitel-com-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Korea AI Telecom Plans Pricing](https://apis.io/plans/koreaaitel-com/koreaaitel-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Korea AI Telecom Rate Limits](https://apis.io/rate-limits/koreaaitel-com/koreaaitel-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://koreaaitel.com/en)
- [Documentation](https://docs.koreaaitel.com/api-reference)
- [Getting started](https://docs.koreaaitel.com/getting-started)
- [Pricing](https://koreaaitel.com/en/pricing)
- [Blog](https://koreaaitel.com/blog)
- [Security](https://koreaaitel.com/security)
- [Terms of service](https://koreaaitel.com/terms)
- [Privacy policy](https://koreaaitel.com/privacy)
- [GitHub](https://github.com/koreaaitel)
- [Status](https://status.koreaaitel.com/)

## API Evangelist rating

**Kin Score 64.0** — strong · rubric 0.46.0 · scored 2026-12-31

| Facet | Score |
|---|---|
| Discoverability | 83.3 |
| Contract quality | 69.4 |
| Contract governance | 79.1 |
| Operational transparency | 61.4 |
| Developer ergonomics | 55.1 |
| Access clarity | 48.5 |

**Agent readiness 71.3** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | yes |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |
| Account Automation | na |

**Regulatory alignment 21.3** — Telecommunications

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/koreaaitel-com/](https://apis.io/providers/koreaaitel-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Korea AI Telecom: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/koreaaitel-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
