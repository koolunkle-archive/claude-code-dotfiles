# Claude Code Dotfiles

> Claude Code에서 사용하는 개인 스킬, 설정, 플러그인·MCP 구성을 관리하고 새 환경에 복원하기 위한 저장소입니다.

## 구성

```text
claude-code-dotfiles/
 ├── skills/                    # 사용자 범위 스킬 (~/.claude/skills)
 │    ├── android-device/       # adb로 Android·Flutter 앱 설치·실행, logcat·크래시·스크린샷·UI 트리 확인
 │    ├── api-contract/         # API 변경 시 서버(Spring/Express)와 클라이언트(Android/Flutter/React) 동기화, 하위 호환
 │    ├── commit-message/       # 저장소별 커밋 메시지 규칙과 이력 메시지 재작성
 │    └── deploy-check/         # 배포 전 git, 비밀 정보·설정, 빌드/테스트/린트 점검 (Android, Flutter, Spring, Node)
 └── settings/
      └── settings.example.json     # 공유 가능한 사용자 설정 예시
```

## 복원 방법

### 스킬

```bash
mkdir -p ~/.claude/skills
cp -r skills/. ~/.claude/skills/
```

스킬을 수정할 때는 이 저장소의 파일을 먼저 고치고 커밋한 뒤, 위 명령으로 다시 복사합니다. 이 저장소가 원본이고 `~/.claude`는 사본입니다.

### 설정

`settings/settings.example.json`의 항목을 `~/.claude/settings.json`에 직접 병합합니다. 기존 설정을 덮어쓰지 않도록 파일을 통째로 복사하지 않습니다.

| 항목 | 설명 |
| --- | --- |
| `attribution` | 커밋과 PR에 Claude Code 서명(Co-Authored-By)과 세션 링크를 넣지 않도록 설정. 이전 버전과도 호환되도록 `false` 대신 빈 문자열과 `sessionUrl: false`를 사용 |
| `permissions.allow` | Gradle·Maven·Flutter·npm 빌드/테스트/린트와 adb 조회 명령을 확인 없이 실행. 배포·삭제 명령은 포함하지 않음 |
| `permissions.deny` | `.env`, 키스토어(`*.jks`, `*.keystore`, `keystore.properties`, `key.properties`) 읽기와 `publish` 명령 차단 |
| `enabledPlugins`, `extraKnownMarketplaces` | 아래 플러그인 목록 중 사용자 범위 플러그인과 외부 마켓플레이스 |
| `autoUpdatesChannel`, `theme` | 업데이트 채널, 테마 |

`autoMode`, `modelSettings`처럼 프로젝트나 기기에 따라 달라지는 설정은 포함하지 않습니다.

## 플러그인

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install frontend-design@claude-plugins-official
claude plugin install postman@claude-plugins-official
claude plugin install typescript-lsp@claude-plugins-official
claude plugin install jdtls-lsp@claude-plugins-official
claude plugin install kotlin-lsp@claude-plugins-official

# 프로젝트 범위: Expo 프로젝트 폴더에서 실행
claude plugin install expo@claude-plugins-official --scope project

# 외부 마켓플레이스
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

| 플러그인 | 용도 |
| --- | --- |
| `frontend-design` | 템플릿처럼 보이지 않는 UI 디자인 가이드 |
| `postman` | API 설계, 테스트, 문서화 |
| `ponytail` | 필요한 최소 변경만 하도록 작업 방식 조정 |
| `expo` | Expo / React Native 개발 (프로젝트 범위) |
| `typescript-lsp`, `jdtls-lsp`, `kotlin-lsp` | TypeScript/JavaScript, Java, Kotlin 언어 서버. 파일 수정 직후 컴파일 오류 확인, 정의·참조 찾기 |

LSP 플러그인은 언어 서버 실행 파일이 `PATH`에 있어야 동작합니다.

- `typescript-lsp`: `npm install -g typescript-language-server typescript@5`. TypeScript 7에는 이 언어 서버가 쓰는 `tsserver.js`가 없으므로 전역 TypeScript는 5로 설치합니다.
- `kotlin-lsp`: [Kotlin LSP 릴리스](https://github.com/Kotlin/kotlin-lsp/releases)에서 Windows용 Standalone 압축 파일을 내려받아 `~/.local/share/kotlin-lsp`에 풀고, `PATH`에 있는 폴더(예: `~/.local/bin`)에 `kotlin-lsp.cmd`를 만듭니다. Java 런타임이 함께 들어 있습니다. 아직 초기 버전이라 Android 프로젝트에서는 일부 기능이 동작하지 않을 수 있습니다.

  ```bat
  @"%USERPROFILE%\.local\share\kotlin-lsp\bin\intellij-server.exe" %*
  ```

- `jdtls-lsp`: [Eclipse JDT.LS](https://download.eclipse.org/jdtls/milestones/)를 내려받아 `~/.local/share/jdtls`에 풀고 `jdtls.cmd`를 만듭니다. 포함된 `jdtls.bat`은 끝에 `pause`가 있어 쓰지 않습니다. Java 21 이상이 필요하므로, 시스템 JDK가 그보다 낮으면 Kotlin LSP에 포함된 런타임을 지정합니다.

  ```bat
  @python "%USERPROFILE%\.local\share\jdtls\bin\jdtls" --java-executable "%USERPROFILE%\.local\share\kotlin-lsp\jbr\bin\java.exe" %*
  ```

## MCP 서버 (사용자 범위)

`claude mcp add`의 기본 범위는 현재 프로젝트(local)이므로, 모든 프로젝트에서 쓰려면 `-s user`를 붙입니다.

```bash
claude mcp add -s user --transport http supabase https://mcp.supabase.com/mcp

# Flutter: Dart SDK 3.9(Flutter 3.35) 이상에 포함된 MCP 서버
claude mcp add -s user --transport stdio dart -- dart mcp-server
```

`dart` MCP 서버를 연결하면 Claude가 `flutter run`으로 실행 중인 앱에 hot reload를 하고, 런타임 오류와 위젯 트리를 읽을 수 있습니다. pub.dev 패키지 검색, 분석, 테스트 실행도 지원합니다.

