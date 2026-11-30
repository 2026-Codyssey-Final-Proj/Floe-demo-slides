<!-- claude-drafted: 2026-11-30 v3 — 운영체제 2차 과제 PELOVA v2 디자인 시스템 전면 이식 + PR #28 (8096a01) 최신 실제 구조 실측 반영 -->

# Floe-demo-slides (v3 · PELOVA Design System · PR #28 반영)

클라우드 컴퓨팅 팀 과제 3조 발표 덱 (**Floe 데모를 코드로 배포하다**).
- **발표 일시:** **2026.12.01 (화) 13:00**
- **팀원 (5명):** **이재엽(PM · 발표) · 송해광 · 오성준 · 김주경 · 박민혁**
- **분량:** 16:9 **22장** (`index.html` · 발표자 노트 `<aside class="notes">` 22장 내장)
- **공개 주소:** https://2026-codyssey-final-proj.github.io/Floe-demo-slides/
- **데모 공개 주소:** https://d2ai5qb4183u6q.cloudfront.net _(S3 + CloudFront 상시 운영 중)_
- **상설 셀프서비스 포털:** https://portal.ivyberyl.com _(온프레미스 상설 Backstage + Authentik SSO)_

## v3 주요 변경 (2026-11-30)

1. **최신 GitHub `origin/main` (`8096a01`, PR #28 `infra 구성 및 템플릿 구조 최신화`) 100% 실측 반영:**
   - **상설 포털 단일화:** Floe 전용 EC2에 Backstage를 중복 구축하던 이전 계획을 제거하고, 상설 포털(`portal.ivyberyl.com`) 하나로 통합.
   - **3개 층 연속 프로비저닝(`plan · apply · destroy` 테스트 통과):** 포털 템플릿(`floe-site` / `floe-sandbox`)이 `infra-provisioning`의 `sandbox.yml` GitHub 러너(OIDC)를 호출해 1층(`infra/`, 자원 11) → 2층(`infra/platform/`, 자원 10) → 3층(`templates/floe-site/skeleton/`, 자원 6)을 차례로 실행하고 `s3-pull`로 사이트 파일까지 동기화.
   - **수동 비밀값 입력 0건:** `infra/platform/tls.tf`가 Cloudflare Origin CA 인증서를 자동 발급해 SSM `SecureString`에 저장하고, `skeleton/`이 Cloudflare DNS A 레코드까지 코드로 자동 생성.
   - **최신 실측 수치:** Terraform `.tf` 파일 **20개**, `resource` **36개**(`data` 15개 별도), `main` 커밋 **37개**(일반 29 + 병합 8), 병합된 PR **8개**(`#1`, `#22~#28`), `terraform-check` CI **6/6 전원 통과**, Jira 티켓 **25개**(에픽 10 + 작업 15).
2. **운영체제 2차 과제 PELOVA v2 디자인 시스템 전면 이식:**
   - 밝은 에디토리얼 장(`#F2F3F8` 바탕 · `#FFFFFF` 카드 · 1px `#E2E5EE` 선 · 강조 파랑 `#2B6BF3`)과 다크 히어로 격자 장(**1 표지 · 6 전체 구성도 · 12 PR #28 3층 파이프라인 · 22 트러블슈팅 및 마무리**, `#0F1218` · `#171B23` · `#8DB0FF`)의 리듬감 있는 교차 배치.
   - Floe 길잡이 물범 **플로로(Floro)** 커스텀 마스코트 및 고해상도 투명 아키텍처 다이어그램 적용.

## 조작 키

| 키 | 동작 |
|---|---|
| `←` `→` / `Space` / `PgUp` `PgDn` | 이전 / 다음 슬라이드 이동 |
| `Home` / `End` | 첫 슬라이드 / 마지막 슬라이드 이동 |
| `F` | 전체 화면 전환 |
| `#1` ~ `#22` | 슬라이드 번호 직접 이동 |
| 인쇄 (`⌘P`) | 1슬라이드 1페이지 PDF 출력 (배경 그래픽 켜기) |

## 보안 및 민감정보 원칙 (`RULES.md` 4절)

- 이 저장소는 공개(`Public`) 저장소이므로 AWS 계정 번호(12자리), 액세스 키, 비밀키, 실제 상태 버킷 전체 이름, 내부 로그인 서버 민감 주소를 절대 포함하지 않는다 (`.github/workflows/pages.yml` 자동 검사 통과).
