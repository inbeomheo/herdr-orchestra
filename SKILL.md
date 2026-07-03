---
name: herdr-orchestra
description: herdr 기반 멀티 에이전트 오케스트레이션. Claude Code가 지휘자로서 codex / grok / gemini / claude(glm) 등 여러 CLI 에이전트를 herdr pane에 띄우고 `pane run` / `pane read`로 메시지를 주고받으며 협업·토론·작업 분배를 수행한다. HERDR_ENV=1 환경에서 "에이전트 오케스트레이션", "멀티 에이전트", "토론시켜", "여러 에이전트", "herdr로 협업" 요청 시 사용. psmux 환경이면 agent-orchestra 스킬 참조.
---

# herdr Orchestra — herdr 멀티 에이전트 오케스트레이션

Claude Code(지휘자)가 herdr 터미널 멀티플렉서로 여러 AI CLI 에이전트를 동시에 띄우고,
메시지를 중계하며 협업·토론·작업 분배를 수행한다.

> **psmux용 자매 스킬:** psmux(Windows tmux 대체) 환경이면 `agent-orchestra`를 쓴다.
> 이 스킬은 **herdr 네이티브**로, psmux의 브로드캐스트 버그·sleep 폴링·수동 레지스트리가 전부 사라진 버전이다.

## 아키텍처

```
         ┌─────────────┐
         │ Claude Code  │  ← 지휘자 (이 세션, focused pane)
         │  (Conductor) │
         └──────┬───────┘
                │ herdr pane run / pane read / pane get
       ┌────────┼────────┬────────┐
       │        │        │        │
      🤖       🤖       🤖       🤖
    codex     grok    claude   기타
   (w7:p1)  (w8:p1)  (w6:p1)  (wN:pM)
```

**원칙**: 지휘자만 herdr를 제어한다. 워커 에이전트는 아무 설정 변경 없이 그냥 실행만 하면 된다.
herdr는 실제 pane ID로 개별 라우팅하므로 psmux 같은 브로드캐스트 문제가 없다.

---

## 0. 전제조건 (반드시 먼저 확인)

```bash
echo "$HERDR_ENV"   # → 1 이어야 함
```

`HERDR_ENV`가 `1`이 아니면 herdr 안에서 실행 중이 아니다. 이 스킬을 쓰지 말고, herdr 밖이라고 알린 뒤 중단한다.

- **herdr 바이너리**: PATH에 있음 (`command -v herdr`). unix 소켓으로 실행 중인 herdr 인스턴스와 통신.
- **워커 에이전트** (원하는 것만): `codex`, `grok`, `gemini`, `claude`, `aider`, `goose` 등. 텍스트 입력·출력 구조면 모두 호환.

---

## ⚠️ 중요: 이 Windows herdr 빌드의 실측 특성 (2026-07-03 검증)

herdr 공식 문서와 **다른 부분**이 있다. 아래는 실측으로 확정된 사실이다. 반드시 따를 것.

| 항목 | 실측 결과 | 대응 |
|------|----------|------|
| **pane ID 포맷** | `w9:p1` (문서의 `1-1` 아님). tab=`w9:t1`, workspace=`w9` | 항상 `list`/`create`/`split` 응답에서 실제 ID를 파싱 |
| **pane 기본 셸** | **PowerShell 5.1** | 셸 명령은 PowerShell 문법 |
| **`pane read` 소스** | `--source visible` ✅ / `recent`·`recent-unwrapped` ⚠️ 불안정(비었다가 부분만) | **읽기는 무조건 `--source visible`** |
| **`herdr wait output`** | ❌ `EmptyResponse`로 실패 | 쓰지 말 것. 폴링으로 대체 (아래) |
| **`herdr wait agent-status`** | ❌ `subscription closed`로 실패 | 쓰지 말 것. `pane get` 폴링으로 대체 |
| **긴 메시지 전송** | `pane run`으로 ~250자 한/영/기호 **손실 0** | `-l`/버퍼페이스트 불필요. 그냥 `pane run` |
| **긴 응답 스크롤아웃** | grok 40줄 응답 중 상단 8줄이 뷰포트 밖으로 밀림. **`recent`·`recent-unwrapped` 둘 다 복구 실패(빈 결과)** | 뷰포트 초과분은 **어떤 소스로도 회수 불가**. 응답을 뷰포트 이내(전체화면 workspace 기준 **~30줄**)로 유지하거나 헤드리스 `-p` 사용 |

> **핵심**: 이 빌드에서 `herdr wait ...` 계열은 불안정하다. 완료 감지는 **`pane get`의 `agent_status` 폴링** + **`pane read --source visible`** 로 한다. (다른 herdr 빌드에서 `wait`가 동작한다면 그것도 병용 가능하지만, 이 환경에서는 폴링을 신뢰한다.)
>
> **업스트림 보고됨 (2026-07-03)**: `wait` 실패 → [ogulcancelik/herdr#963](https://github.com/ogulcancelik/herdr/issues/963), `recent` 소스 빈 결과 → [ogulcancelik/herdr#962](https://github.com/ogulcancelik/herdr/issues/962). 두 이슈가 닫히면 해당 우회는 재검증 후 제거 가능.

---

## 1. 세션 파악 — 라이브 레지스트리

psmux와 달리 herdr는 실행 중인 에이전트를 **자동 감지**한다. 수동으로 매핑을 외울 필요가 없다.

```bash
herdr pane list
```

각 pane에 대해 JSON으로 다음을 준다: `pane_id`, `agent`(codex/claude/grok/…), `agent_status`(idle/working/blocked/done/unknown), `label`, `cwd`, `focused`, `workspace_id`, `tab_id`.

**`focused: true`인 pane이 지휘자(나) 자신이다.** 나머지가 워커 후보.

깔끔한 레지스트리 추출:

```bash
herdr pane list | python -c "import sys,json
for p in json.load(sys.stdin)['result']['panes']:
    me=' (ME)' if p.get('focused') else ''
    print(f\"{p['pane_id']:8} {p.get('agent','shell'):8} {p.get('agent_status','-'):8} {p.get('label','')}{me}\")"
```

출력 예:
```
w2:p1    claude   working  claude(moderator) (ME)
w6:p1    claude   idle     glm
w7:p1    codex    idle     codex
w8:p1    grok     idle     grok
```

> herdr가 자동 감지하는 에이전트: pi, claude, codex, copilot, devin, droid, kimi, opencode, kilo, hermes, qodercli, cursor, grok 등. `glm`(Z.AI 백엔드 Claude Code 래퍼)은 `claude`로 감지된다.

---

## 2. 워커 pane 준비

이미 워커 에이전트가 떠 있으면(`pane list`에 보이면) 2단계는 건너뛴다. 새로 띄우려면:

### A. 같은 탭 안에서 분할 (사이드바이사이드)

```bash
# 오른쪽으로 분할, 포커스는 내 pane에 유지
NEW=$(herdr pane split w2:p1 --direction right --no-focus \
  | python -c "import sys,json; print(json.load(sys.stdin)['result']['pane']['pane_id'])")
echo "new pane: $NEW"
# --direction down 으로 아래로 분할도 가능
```

### B. 별도 탭 (서브컨텍스트 분리)

```bash
herdr tab create --workspace w2 --label workers
# 응답 result.tab.tab_id, result.root_pane.pane_id 파싱
```

### C. 별도 workspace (시끄러운/전체화면 에이전트 격리) — 권장 for grok

grok 같이 TUI를 화면 가득 repaint하는 에이전트는 좁은 분할 pane에서 출력이 스크롤 아웃되어 안 읽힌다. **자기 workspace를 주면** TUI가 제대로 렌더되고 `pane read --source visible`로 다 잡힌다.

```bash
herdr workspace create --no-focus --label grok \
  | python -c "import sys,json; r=json.load(sys.stdin)['result']; print(r['workspace']['workspace_id'], r['root_pane']['pane_id'])"
# 또는 기존 pane을 옮기기: herdr pane move <pane> --new-workspace --label grok
```

**응답 구조(실측):**
- `workspace create` → `result.workspace.workspace_id`, `result.tab.tab_id`, `result.root_pane.pane_id`
- `tab create` → `result.tab.tab_id`, `result.root_pane.pane_id`
- `pane split` → `result.pane.pane_id`

---

## 3. 에이전트 실행

새 pane은 PowerShell 셸로 뜬다. 여기서 에이전트 명령을 실행한다.

```bash
# Codex
herdr pane run w7:p1 "codex"

# grok — 오케스트레이션엔 헤드리스 -p 권장 (아래 8절 참조)
herdr pane run w8:p1 "grok --no-alt-screen"

# Claude Code (별도 인스턴스)
herdr pane run w6:p1 "claude"

# Gemini (flash 모델 권장)
herdr pane run w9:p1 "gemini --model gemini-2.5-flash"
```

### 실행/준비 확인 — 폴링

`wait output`이 이 빌드에서 안 되므로, `agent_status`가 `unknown`(plain shell) → `idle`(에이전트 준비됨)로 바뀌는지 폴링하거나 화면을 직접 읽는다.

```bash
# agent_status가 idle/working로 잡히면 에이전트 프로세스 감지 완료
herdr pane get w7:p1 | python -c "import sys,json; print(json.load(sys.stdin)['result']['pane'].get('agent_status'))"

# 또는 화면에서 프롬프트 확인
herdr pane read w7:p1 --source visible --lines 15
```

프롬프트(`›`, `>`, `❯` 등)가 보이면 준비 완료.

---

## 4. 통신 프로토콜

### 메시지 보내기 — `pane run` (텍스트 + Enter 한 번에)

```bash
herdr pane run w7:p1 "이 코드에서 버그를 찾아줘. 파일: src/api/auth.ts"
```

- **긴 메시지도 그대로 OK.** 실측: ~250자 한글+영어+기호+슬래시+따옴표 혼합이 손실 없이 전달됨. psmux의 `-l` 플래그·`C-m`·버퍼페이스트가 **전혀 필요 없다.**
- `/`가 경로로 변환되는 문제 없음 (herdr는 리터럴 전송).

### 나눠 보내기 — send-text + send-keys

TUI가 Enter를 조기 제출로 처리하는 경우, 본문을 먼저 넣고 따로 제출:

```bash
herdr pane send-text w7:p1 "여러 줄 프롬프트의 본문 ..."
herdr pane send-keys w7:p1 Enter
```

- `pane send-text` = Enter 없이 텍스트만
- `pane send-keys <pane> Enter|Escape|Down|C-m ...` = 키 입력
- **여러 줄 프롬프트 주의**: 에이전트 TUI마다 개행을 소프트 줄바꿈으로 볼지 제출로 볼지 다르다. 안전하게: 프롬프트를 **한 줄로** 합쳐 `pane run` 하거나, grok은 헤드리스 `-p`(8절)를 쓴다.

### 응답 읽기 (워커 → 지휘자)

```bash
# 이 빌드에서 신뢰 가능한 유일한 소스: visible
herdr pane read w7:p1 --source visible --lines 40

# TUI 피드백 루프용 ANSI 스냅샷
herdr pane read w7:p1 --ansi --lines 40
```

> `--source recent` / `recent-unwrapped`는 이 빌드에서 불안정하다(비어 있거나 일부만). **믿지 말고 `--source visible`을 쓸 것.** 단, visible은 정의상 **뷰포트(꼬리)** 만 준다 → 긴 출력이 위로 스크롤되면 놓칠 수 있으니, verbose 에이전트는 헤드리스(예: `grok -p`)로 받거나 pane을 크게 키운다.

### 완료 감지 (sleep 무한대기 대신 폴링)

`wait` 계열이 불안정하므로 `agent_status`를 폴링한다. 에이전트는 작업 중 `working` → 끝나면 `idle`/`done`으로 전이한다.

```bash
# 완료 대기: agent_status가 working을 벗어나 idle/done이 될 때까지 폴링
agent_wait() {
  local pane="$1" timeout="${2:-120}" elapsed=0
  while [ "$elapsed" -lt "$timeout" ]; do
    local st=$(herdr pane get "$pane" \
      | python -c "import sys,json; print(json.load(sys.stdin)['result']['pane'].get('agent_status',''))")
    case "$st" in
      idle|done) echo "READY ($st)"; return 0 ;;
    esac
    sleep 3; elapsed=$((elapsed+3))
  done
  echo "TIMEOUT after ${timeout}s (last=$st)"; return 1
}
# 사용: 작업 보낸 뒤
agent_wait w7:p1 120
herdr pane read w7:p1 --source visible --lines 60
```

> 팁: 작업을 막 보낸 직후엔 아직 `idle`일 수 있다(감지 지연). 확실히 하려면 잠깐(2–3초) 기다렸다가 `agent_wait`을 걸거나, 화면에 "working/thinking" 스피너가 사라졌는지 `pane read`로 교차 확인한다.

---

## 5. 오케스트레이션 패턴

패턴 자체는 도구 무관이다. herdr에선 라우팅이 pane ID로 개별 격리되므로 안심하고 병렬 전송할 수 있다.

### 패턴 A: 병렬 질의 (같은 질문, 다른 에이전트)
```
1. 모든 워커에 동일 질문 pane run
2. 각 워커 agent_wait 후 pane read 수집
3. 지휘자가 종합·비교
```
용도: 코드 리뷰, 아키텍처 의견, 브레인스토밍

### 패턴 B: 토론 (교차 전달)
```
1. 주제를 모든 워커에 전송 → 각 입장 수집
2. 상대 입장을 전달하며 반박 요청 (라운드 반복)
3. 지휘자가 최종 종합
```
용도: 설계 결정, 트레이드오프 분석, 기술 선택

### 패턴 C: 파이프라인 (순차 처리)
```
에이전트A(작업1)→결과 → 에이전트B(작업2)→결과 → 에이전트C(작업3)
```
용도: 분석→구현→리뷰, 초안→편집→검수

### 패턴 D: 작업 분배 (분할 정복)
```
큰 작업 N분할 → 각 워커에 다른 하위작업 → 전부 수집 → 지휘자 통합
```
용도: 대량 파일 분석, 멀티 리포 조사, 배치 작업

### 패턴 E: 교차 검증 (Cross-Verify)
서로 다른 모델은 서로 다른 편향을 가진다. 중요한 결정은 N개 합의로 검증.
```
1. 동일 검증 프롬프트를 모든 워커에: "이 코드에 보안 취약점? PASS/FAIL + 이유"
2. 전원 PASS여야 통과. 하나라도 FAIL이면 재검토
3. 불일치 시 FAIL 사유를 다른 워커에 전달해 재평가
```
**핵심 원칙**: 1개 모델의 "LGTM"을 신뢰하지 말라. 3개 모델이 독립적으로 합의해야 한다.

### 패턴 F: 상태 머신 (워크플로우 강제)
```
IDLE → DISPATCHED → COLLECTING → VERIFIED → COMMITTED
```
각 상태에서 다음으로만 전이. 건너뛰기 불가. herdr의 `agent_status`가 DISPATCHED→COLLECTING 전이의 신호가 된다.

---

## 6. 헬퍼 함수 (선택)

```bash
# 메시지 보내기
agent_send() { herdr pane run "$1" "${*:2}"; }

# 응답 읽기 (visible 고정)
agent_read() { herdr pane read "$1" --source visible --lines "${2:-40}"; }

# 상태 조회
agent_status() {
  herdr pane get "$1" | python -c "import sys,json; print(json.load(sys.stdin)['result']['pane'].get('agent_status'))"
}

# 보내고 → 완료 대기 → 읽기 (agent_wait은 4절 정의)
agent_ask() {
  local pane="$1" to="${2:-120}"; agent_send "$pane" "${*:3}"
  sleep 2; agent_wait "$pane" "$to"; agent_read "$pane" 60
}

# 사용 예
agent_ask w7:p1 120 "이 함수의 시간복잡도를 분석해줘"
```

---

## 7. 에이전트별 주의사항

### Codex CLI (`codex`)
- pane 셸이 PowerShell → `/` 경로 이슈 없음
- herdr가 자동 감지(`agent:"codex"`) → `agent_status`로 완료 판단 가능
- 첫 실행 시 trust/승인 다이얼로그가 있으면 `pane send-keys <pane> Enter`로 통과

### grok (Grok Build TUI) — **헤드리스 `-p` 강력 권장**
- **긴 출력(코드 블록)을 라이브 TUI에서 스크래핑하지 말 것.** grok은 전송 화면을 커서 이동으로 repaint해서 긴 블록 상단이 read 버퍼 밖으로 스크롤 아웃된다 (`--no-alt-screen`으로도 해결 안 됨, 검증됨).
- **오케스트레이션·답 회수엔 헤드리스:** Bash 툴로 직접 실행이 가장 깔끔.
  ```bash
  grok -p "<프롬프트>" [--output-format plain|json] [--json-schema '{...}'] \
       [-m MODEL] [--effort low|medium|high|xhigh|max] [--cwd DIR]
  ```
  전체 응답을 stdout에 출력하고 종료(exit 0). `--json-schema`로 파싱 가능한 JSON 강제.
- **헤드리스도 stateful**: `grok -p "..."` 후 `grok -c -p "..."`(또는 `--resume <id>`)로 같은 대화 이어감. 헤드리스가 잃는 건 라이브 스트리밍뿐, 메모리 아님.
- 라이브 TUI로 grok을 볼 거면 **자기 workspace(전체화면)** 로 격리(`herdr workspace create --label grok`)해야 답이 읽힌다. 좁은 분할에서 "멈춘 것처럼" 보이면 실제로 멈춘 게 아니라 답이 스크롤 아웃된 것 — 전체화면으로 옮겨라. 완료 마커: `Turn completed in Ns`.
- **전체화면 workspace라도 뷰포트 초과분은 못 읽는다 (2026-07-03 실측):** 짧은/중간 응답(전체화면 기준 **~30줄 이내**)은 라이브 TUI + `pane read --source visible`로 손실 0·헤드리스와 동등하게 회수된다(프롬프트 전송·`Turn completed` 완료 감지 포함). 하지만 40줄 응답 테스트에서 상단 8줄이 스크롤 아웃됐고 `--source recent`/`recent-unwrapped`로도 복구 실패(둘 다 빈 결과) → **초과분은 어떤 소스로도 회수 불가.** 결론: 토론 발언·판정·투표처럼 짧은 회신은 헤드리스 불필요, **긴 코드 블록/보고서만** 헤드리스 `-p`(또는 프롬프트에 "N줄/문장 이내" 제약).
- TUI 런치 시 "Run Grok Build in which directory?" 다이얼로그가 첫 프롬프트를 삼킴 → `pane send-keys <pane> 1` 후 `Enter`로 답한 뒤 작업 전송. (헤드리스 `-p`엔 이 다이얼로그 없음.)
- 참고: grok은 herdr **자동 감지**는 되지만 `herdr integration install` 목록엔 없다 → 프로세스 감지 상태만 제공(그래도 멀티플렉싱엔 충분).

### Gemini CLI (`gemini`)
- 무료 티어 high-demand 에러 잦음 → `gemini --model gemini-2.5-flash` 권장
- Trust 다이얼로그 자동 처리(`pane send-keys <pane> Enter`) 필요할 수 있음

### Claude Code / glm (`claude`)
- `glm`은 Z.AI GLM 백엔드 Claude Code 래퍼 → herdr는 `claude`로 감지
- 별도 인스턴스 실행 시 토큰 이중 과금 주의(지휘자 + 워커)
- 무인 실행이 필요하면 `--dangerously-skip-permissions` 고려

### 범용 (신규 에이전트 추가 시)
1. pane 준비: `herdr pane split <내pane> --direction right --no-focus`
2. 실행: `herdr pane run <새pane> "에이전트명"`
3. 감지 확인: `herdr pane get <새pane>` → `agent_status`가 잡히는지
4. 읽기 확인: `herdr pane read <새pane> --source visible`

---

## 8. 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `pane read`가 비어 있음/일부만 | `--source recent`/`recent-unwrapped` 불안정 | `--source visible` 사용 |
| 긴 출력이 다 안 읽힘 | visible은 뷰포트만 봄, 위쪽 스크롤아웃 (실측: grok 40줄 中 상단 8줄 유실). **`recent`/`recent-unwrapped`도 복구 못 함(빈 결과)** | 응답을 뷰포트 이내(전체화면 기준 **~30줄**)로 제약(프롬프트에 "N줄/문장 이내") or 헤드리스(`grok -p`)로 받기 |
| `wait output`이 `EmptyResponse` | 이 빌드의 wait 서브시스템 불안정 | `pane get` + `pane read --source visible` 폴링 |
| `wait agent-status`가 `subscription closed` | 동일 | `agent_wait()` 폴링(4절) |
| 오래된 pane ID가 안 맞음 | 탭/pane 닫히면 ID 압축(compact)됨 | 매번 `pane list`/`split` 응답에서 현재 ID 재파싱 |
| grok 응답이 안 읽힘 | 좁은 pane에서 TUI repaint로 스크롤 아웃 | grok을 자기 workspace로 이동 or 헤드리스 `-p` |
| grok 첫 프롬프트 무시됨 | "which directory?" 다이얼로그 | `send-keys 1` + `Enter` 먼저 |
| 긴 프롬프트가 조기 제출됨 | 에이전트 TUI가 개행을 Enter로 처리 | 한 줄로 합쳐 `pane run`, 또는 send-text 후 send-keys Enter |
| agent_status가 계속 unknown | plain shell이거나 미감지 에이전트 | 정상. 화면 프롬프트를 `pane read`로 직접 판단 |
| high demand 에러 (gemini) | API 트래픽 초과 | 모델 변경(flash) 또는 재시도 |

---

## 9. 세션 정리

```bash
# 특정 워커 pane 종료
herdr pane close w9:p2

# 탭/워크스페이스 통째로 종료
herdr tab close w9:t1
herdr workspace close w9
```

지휘자(focused pane)는 닫지 말 것.

---

## 실행 체크리스트

지휘자(Claude Code)가 오케스트레이션을 시작할 때:

1. [ ] `echo $HERDR_ENV` → `1` 확인 (아니면 중단)
2. [ ] `herdr pane list` → 라이브 레지스트리 확인, 내 pane(focused) 식별
3. [ ] 필요한 워커가 없으면 `pane split` / `tab create` / `workspace create`로 준비 (응답에서 ID 파싱)
4. [ ] 각 pane에 에이전트 `pane run`, `pane get`으로 감지 확인
5. [ ] 오케스트레이션 패턴(A~F) 선택
6. [ ] 작업 전송(`pane run`) → `agent_wait` 폴링 → `pane read --source visible` 수집
7. [ ] 지휘자가 종합/검증/반영
8. [ ] `pane close` / `workspace close`로 정리

## 에이전트 레지스트리

psmux와 달리 **수동 관리 불필요** — `herdr pane list`가 실시간으로 준다. 필요하면 스냅샷만:

```
AGENTS (herdr pane list 기준):
  codex   → w7:p1   (GPT-5.x, 코딩 특화)
  grok    → w8:p1   (헤드리스 -p 권장)
  glm     → w6:p1   (claude로 감지, GLM 백엔드)
  claude2 → wN:pM   (범용)
```

지휘자는 `agent_status`와 label을 보고 작업 성격에 맞는 에이전트에 배정한다.
