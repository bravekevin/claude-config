# claude-config — 개인 Claude Code 전역 지침 정본

## 🆕 새 Mac 준비 (이것만 복사)
터미널에 붙여 넣는다. Mac 비밀번호, GitHub·Vercel 브라우저 로그인만 직접 한다.
```bash
curl -fsSL https://raw.githubusercontent.com/bravekevin/claude-config/main/bin/mac-setup | bash
```
Claude 세션에 맡길 때: **"github.com/bravekevin/claude-config 보고 이 Mac 준비 안내해줘"** — Claude가 이 README 를 읽고 순서를 안내한다(비밀번호 입력은 직접).
컴퓨터를 잃어버려서 다시 시작하는 경우: 세션에 **"집 Mac을 잃어버렸어. github.com/bravekevin/claude-config 보고 새 Mac에서 다시 시작하게 안내해줘"** — 설치 후 비공개 저장소의 `LOST_DEVICE.md` 2장 순서를 따른다.
자세한 설명은 [`dev-sync.md`](dev-sync.md).

---
Mac 여러 대와 클라우드 세션이 같은 지침을 쓰기 위한 저장소.

**공개 저장소다(2026-10-30 전환 — 클라우드 세션이 인증 없이 받게).** 비밀값·이메일·회사 내부 정보는 넣지 않는다(이름·절차만).

| 파일 | 쓰는 곳 |
|---|---|
| `CLAUDE.md` | 공통 — 한글·질문 창·코딩 태도(karpathy 요약)·사용량·GitHub·메일 안내 |
| `mail.md` · `usage.md` | 메일 작업 때만 읽는 메일 지침 · 사용량 실측 근거(자동으로 싣지 않음) |
| `mac.md` | Mac 만 — Keychain(`tok`) 토큰 정책 |
| `cloud.md` | 클라우드만 — 네트워크 시크릿 전제의 비밀값 규칙 |
| `dev-sync.md` | GitHub 중심 개발 환경 — 분실 대비·여러 컴퓨터 동기화 안내 |
| `bin/git-safety` | 저장소 점검(`audit`)·GitHub 백업(`backup`) |
| `bin/devserver-watchdog` | 유휴 next dev 종료·메모리 경고(launchd 1시간마다, plist 는 `~/Library/LaunchAgents/com.claude-config.devserver-watchdog.plist`) |
| `prompts/*.md` | Claude 지시문: 새 Mac 준비·프로젝트 옮기기·옛 폴더 정리 |
| `bin/mac-setup` | 새 Mac 한 번에 준비: Homebrew·gh·node·pnpm·vercel 설치, 로그인, dev-bootstrap, 프로젝트 clone (`curl … \| bash`) |
| `bin/dev-bootstrap` | 새 Mac 준비: 비공개 저장소 clone·메모리 링크·hook·PATH |

## 연결
- Mac: `git clone https://github.com/bravekevin/claude-config.git ~/.claude-config` 뒤 `~/.claude/CLAUDE.md` 를 아래 두 줄로 둔다. 사용자 수준 SessionStart 훅이 `git -C ~/.claude-config pull --ff-only` 로 갱신한다.
  ```
  @~/.claude-config/CLAUDE.md
  @~/.claude-config/mac.md
  ```
- 클라우드: 환경 설정 스크립트가 clone 하고 `~/.claude/CLAUDE.md` 를 `@~/.claude-config/CLAUDE.md` + `@~/.claude-config/cloud.md` 로 쓴다.

지침 수정은 이 저장소 커밋으로만 한다. `~/.claude/CLAUDE.md` 를 직접 고치지 않는다.

## 새 Mac 준비 (2026-10-31)
프로젝트와 무관한 공통 준비다. 프로젝트별 개인 준비(키 이름·민감 폴더·DB 도구)는 비공개 저장소 `claude-private/runbooks/<프로젝트>-new-mac.md` 에 둔다 — 이 공개 저장소에도, 팀이 함께 쓰는 프로젝트 저장소에도 적지 않는다(2026-11-23).

1. **도구**: Claude 데스크톱 앱(로그인 후 Remote Control 켜기), Homebrew, git, `gh`(작업 계정을 활성으로), Node 22(nvm), Docker Desktop, Chrome + Claude in Chrome.
2. **전역 지침**: 이 저장소를 받아 `~/.claude/CLAUDE.md` 를 import 두 줄로 둔다(위 '연결'). 기존 파일이 있으면 먼저 백업한다.
   ```bash
   git clone https://github.com/bravekevin/claude-config.git ~/.claude-config
   ```
3. **자동 준비(2026-11-08)**: 아래 한 줄이 지침 갱신 hook, 비공개 저장소(`<계정>/claude-private`: 메모리·`tok` 정책 사본·분실 대응표) clone, 메모리 링크, 메모리 동기화 hook, PATH 를 맞춘다. 여러 번 실행해도 안전하다.
   ```bash
   ~/.claude-config/bin/dev-bootstrap
   ```
4. **`tok`**: 스크립트·정책 사본은 비공개 저장소 `tokens/` 에 있다. Keychain 값은 옮겨지지 않는다 — 인벤토리의 이름 목록대로 `tok set` 으로 다시 넣는다(키 이름이 있으니 이 공개 저장소에는 올리지 않는다).
5. **프로젝트**: `~/Dev/<프로젝트>` 에 clone 한다(iCloud 밖, 모든 컴퓨터 같은 경로). 자세한 순서는 `dev-sync.md`.
6. **확인**: 새 세션에서 이 저장소의 지침(한글·질문 창 등)이 적용되는지 본다. `/context` 의 Memory files 에 `~/.claude-config/CLAUDE.md`·`mac.md` 가 보이면 된다.
