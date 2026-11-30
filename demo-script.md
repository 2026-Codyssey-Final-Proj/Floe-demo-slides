# 3조 시연 대본 v4 — 누르는 차례와 할 말 (약 4분 30초)

- 언제: 발표 11장 "시연은 이 차례로"에서 시작하고, 끝나면 12장으로 돌아간다
- 누가: 이재엽 (화면 조작 · 말)
- 원칙: AWS를 바꾸는 명령(apply · destroy)은 누르지 않는다. terraform plan만 현장에서 돌린다. plan은 목록만 보여 주고 AWS를 바꾸지 않는다

---

## 발표 전 준비 (12:30까지)

- 브라우저 탭 넷을 이 차례로 열어 둔다: ① floe.ivyberyl-lab.com ② portal.ivyberyl.com (미리 GitHub로 로그인) ③ GitHub Floe-demo-page PR #28 ④ Jira AWS2026 보드
- **노트북에 Terraform이 있는지:** 터미널에서 `terraform version` → 1.11 이상이어야 한다
  - 12/1 08:30 확인: 이 Mac에는 `terraform`이 없고 `~/.aws` 설정도 없다. 발표 노트북이 이 Mac이면 먼저 설치 · 로그인이 필요하다 (설치는 재엽 님이 결정)
- **AWS 로그인 확인:** `aws sts get-caller-identity --profile floe-demo`
  - 답이 나오면 된다. 계정 번호가 보이므로 **발표 화면에는 띄우지 않는다**
- **폴더 준비:** Floe-demo-page 저장소에서 `main`을 받고 1층 폴더로 들어간다
  - `git switch main && git pull` (본 폴더가 다른 브랜치면 먼저 저장 상태 확인)
  - `cd infra`
  - `terraform init`
- **plan을 한 번 미리 돌려 보기:** `terraform plan -var aws_profile=floe-demo`
  - 마지막 줄을 적어 둔다: `No changes` 또는 `Plan: 11 to add, 0 to change, 0 to destroy`
  - **`to destroy`가 0이 아니면** 시연에서 plan을 빼고 바로 아래 "plan이 안 될 때"로 간다
- 터미널은 창 하나, 글자 크게(⌘ +), 위치는 `infra/` 폴더에 둔다
- 12/1 08:06 확인: floe.ivyberyl-lab.com · /intro/ · /navigator/ · portal.ivyberyl.com 모두 응답 200
- 화면이 안 열리면: 발표 10장(지금 떠 있습니다)과 12장으로 말로 설명한다

---

## 1. Floe 데모 사이트 — 1분 30초

- 누르는 것: 탭 ① floe.ivyberyl-lab.com
- 할 말: "저희가 포털로 배포한 소개 서버, EC2에서 나오는 화면입니다."
- 누르는 것: **Floe 소개 보기** → 소개 페이지를 천천히 아래로
- 할 말: "길잡이 물범 플로로가 AI 코딩을 단계별로 안내하는 앱의 소개 페이지입니다."
- 누르는 것: 뒤로 → 내비게이터 카드(/navigator/) → 오른쪽 **섬 펼치기**
- 할 말: "서버나 AI 키 없이, 브라우저 안에서 연습 데이터로 도는 데모입니다. 파일 81개가 그대로 올라가 있습니다."

## 2. 포털 로그인 — 1분

- 누르는 것: 탭 ② portal.ivyberyl.com → **SIGN IN** → 로그인 화면 아래 **GitHub 아이콘** (미리 로그인했으면 바로 포털)
- 할 말: "팀원은 AWS 키 없이 GitHub 계정으로만 포털에 들어옵니다."
- 누르는 것: 템플릿 목록에서 **floe-site** 템플릿 → 양식 칸과 plan · apply · destroy 고르는 칸을 보여 주기만 한다 (실행 단추는 누르지 않는다)
- 할 말: "이 양식 하나가 Terraform 세 층을 만듭니다. 그 첫 단계인 plan을 제 노트북에서 직접 돌려 보겠습니다."

## 3. 터미널에서 terraform plan — 1분 30초

- 누르는 것: 터미널로 바꾼다 (이미 `infra/` 폴더)
- 치는 것:

  ```
  terraform plan -var aws_profile=floe-demo -no-color | grep -E "will be|must be|Plan:|No changes"
  ```

  - 뒤의 `grep`은 화면에 버킷 이름 · 계정 번호 같은 값이 길게 나오지 않게, 바뀔 자원 이름과 마지막 합계만 남긴다
- 돌아가는 동안 할 말 (10 ~ 30초): "지금 1층 코드, 파일 보관소와 배달망을 plan으로 돌립니다. plan은 코드대로 하면 무엇이 바뀌는지 목록만 보여 주고, AWS는 건드리지 않습니다."
- 화면에서 보여 줄 것: 맨 아래 한 줄
  - `No changes` 이면: "코드와 지금 AWS가 똑같다는 뜻입니다."
  - `Plan: 11 to add, 0 to change, 0 to destroy` 이면: "이 노트북에는 상태 기록이 없어서 자원 11개를 새로 만들 것으로 나옵니다. 실제 배포는 상태 기록을 가진 러너가 포털 버튼으로 합니다. 지우는 것은 0개입니다."
- 끝맺는 말: "apply는 오늘 누르지 않습니다. 같은 plan을 러너가 PR 28번에서 세 층 모두 돌려 통과했습니다."

### plan이 안 될 때 (오류 · 1분 넘게 멈춤 · 로그인 실패)

- 누르는 것: `Ctrl + C` → 슬라이드 **12장**으로 넘긴다
- 할 말: "현장 네트워크 때문에 plan이 멈췄습니다. 같은 plan은 러너가 PR 28번에서 세 층 모두 돌려 통과했고, 이 장이 그 기록입니다." → 12장 설명을 이어 간 뒤 4번으로

## 4. PR #28 · Jira — 30초

- 누르는 것: 탭 ③ PR #28 → 본문의 "plan, apply destroy에 대한 테스트를 통과함" 줄
- 할 말: "11월 30일에 병합한 PR 28번입니다. 세 층 plan, apply, destroy 시험을 통과한 뒤 합쳤습니다."
- 누르는 것: 탭 ④ Jira 보드
- 할 말: "일은 Jira 일감으로 나누고, 일감마다 브랜치와 PR로 이어 갔습니다."
- 슬라이드 12장으로 돌아간다

---

## 재엽 님이 확인할 것

- 발표 노트북에 `terraform` · AWS 로그인(`floe-demo` 프로필)이 있는지 (이 Mac에는 12/1 08:30 기준 둘 다 없다)
- 2번 포털 메뉴 이름(템플릿 목록 위치)
