# TUK-Shell (ClbeeQuest) 에이전트 가이드

## 프로젝트 개요
- 한국공학대학교 AI소프트웨어학과 커스텀 C11 미니 쉘(`TUK-OS > `) 저장소입니다.
- 기본 브랜치는 `Jongwoo0101`이며, 호스트 환경별 3개 C 쉘 에디션(`src/bash`, `src/powershell`, `src/zsh`), 캠퍼스 데이터(`data/campus/`), 기획·설계·검증 문서(`docs/`)로 구성됩니다.
- 내장 명령(`cd`, `pwd`, `help`, `exit`, `jobs`, `top`), 외부 명령 실행(`&` 백그라운드 포함), `/proc`(또는 Win32) 기반 리소스 조회, `.tuk_history` 저장, 캠퍼스 명령(`schedule`, `bus`, `bob`, `notice`, `map`, `weather`, `contact`)을 제공합니다.

## 구조와 의존 방향
- `src/bash/`: POSIX(Linux/macOS) Bash 파트 (`Makefile`, `include/*.h`, `src/*.c`, `run.sh`, `tests/`)
- `src/powershell/`: POSIX + Windows 네이티브 파트 (`Makefile`, `Makefile.win`, `include/platform.h`, `src/platform.c`, `run.sh`, `run.ps1`, `tests/`)
- `src/zsh/`: POSIX Zsh 파트 (`Makefile`, `include/*.h`, `src/*.c`, `testresult.md`, `log/`)
- `data/campus/`: 캠퍼스 명령용 파이프 구분 텍스트(`bob.txt`, `bus.txt`, `contact.txt`, `links.txt`, `map.txt`, `notice.txt`, `schedule.txt`, `weather.txt`) 및 `pdf/`
- `docs/`: `10_planning/`, `20_design/`, `30_guidelines/05_개발철칙명세서.md`, `40_verification/`, `90_reference/`
- 모듈 의존 방향 (순환 의존 없음, `include/*.h` 및 `graphify`로 확인):
  - `src/bash`·`src/powershell`: `main.c` → `{parser, commands, process, history, welcome}` / `commands.c` → `{campus, executor, parser, process}` / `campus.c` → `{campus_data, notice, parser}` / `executor.c` → `process` / `process.c` → `system_info` (`powershell`은 `platform.h`로 OS 호출 추상화)
  - `src/zsh`: `main.c` → `{parser, executor, process, history, welcome}` / `executor.c` → `{commands, campus, process}` / `commands.c` → `process` / `process.c` → `system_info`

## 빌드·실행·테스트·린트 명령
별도 패키지 설치는 필요 없으며 C11 컴파일러(`gcc`/`clang`)와 `make`를 사용합니다.

### 실행해 확인한 명령 (macOS, Apple clang + GNU Make)
```sh
# 3개 쉘 클린 빌드 (모두 -Wall -Wextra -std=c11 경고 0건 확인)
make -C src/bash clean all
make -C src/powershell clean all
make -C src/zsh clean all

# 자동 회귀 테스트 + unit_system_info 단위 테스트 (각 PASS=70 FAIL=0 확인)
# 주의: WORK 인자 경로에 공백이 있으면 실패하므로 공백 없는 임시 디렉터리를 지정할 것
bash src/bash/tests/run_tests.sh src/bash/tuk_shell /tmp/tuk_test_bash
bash src/powershell/tests/run_tests.sh src/powershell/tuk_shell /tmp/tuk_test_ps

# 빌드 산출물 정리
make -C src/bash clean && make -C src/powershell clean && make -C src/zsh clean
```

### 환경상 실행하지 못한 명령
- 대화형 실행 및 시연: `./src/bash/run.sh`, `./src/powershell/run.sh`, `src/bash/tests/stage_demo.sh`, `src/powershell/tests/stage_demo.sh`
- Windows 네이티브 빌드·실행·스모크: `mingw32-make.exe -C src/powershell -f Makefile.win`, `src/powershell/run.ps1`, `src/powershell/tests/native_smoke.ps1` (Windows 호스트 부재)
- Linux(glibc) 실컴파일 및 실제 `/proc` 런타임 조회 (macOS에서 미실행; `TUK_PROC_ROOT` fixture 단위 테스트로만 간접 검증)
- 전용 린터/포매터 설정은 없음(`src/bash/.clangd`만 존재하며, 컴파일 시 `-Wall -Wextra -std=c11`이 현재 유일한 정적 검사)

## 도메인 규칙 및 보안 원칙
- `docs/30_guidelines/05_개발철칙명세서.md` 기준을 따릅니다:
  - `main.c`는 진입점·초기화·REPL 흐름 제어만 담당하며 100줄 이하를 목표로 합니다.
  - 모든 `malloc` 지점에 대응 `free` 시점 주석을 남기고, 백그라운드 종료 회수 및 쉘 종료 시 힙 메모리와 `.tuk_history` 스트림을 누수 없이 정리합니다.
  - 시스템 콜·표준 라이브러리 반환값을 반드시 검증하고 실패 시 `perror`로 보고합니다.
  - `.tuk_history` 또는 캠퍼스 데이터 로드 실패 시 경고만 출력하고 REPL을 계속 유지합니다(장애 격리).
  - 입력 제약은 `MAX_INPUT_LENGTH(1024)`, `MAX_ARGS(64)`이며, 현재 단계에서는 파이프(`|`), 리다이렉션(`<`, `>`), 따옴표 구문을 차단합니다.
  - 프롬프트(`TUK-OS > `, TU BLUE), 시스템 알림(TU SKY BLUE), 캠퍼스 출력(TU MINT) 색상과 함께 단색 터미널용 텍스트 표기(`[bg]`, `[done]` 등)를 유지합니다.
  - 테스트·실행 주입용 환경변수 규약(`TUK_CAMPUS_DATA`, `TUK_PROC_ROOT`, `TUK_NOTICE_FIXTURE`)을 깨지 않습니다.
- 보안 원칙: 외부 명령 실행, 런처 스크립트, 경로 해석, 입력·문자열 파싱, 네트워크 응답 처리 코드를 바꿀 때는 인자 이스케이프·버퍼 경계 검사·응답 크기 제한 등 보안 점검을 반드시 거칩니다.

## 건드리면 안 되는 것
- 팀 공동 저장소이므로 기본 브랜치 `Jongwoo0101`에 직접 푸시하거나 force push·기록 재작성을 하지 않습니다.
- `data/campus/` 실데이터·PDF와 `docs/` 제출 문서(`.docx`, `.hwp`)를 임의로 삭제·변형하지 않습니다.
- 빌드 산출물(`tuk_shell`, `build/`)과 `.tuk_history`를 커밋하지 않습니다.
- 각 쉘(`bash`/`powershell`/`zsh`)의 `include/*.h` 공개 인터페이스를 변경할 때는 타 파트·테스트 호환성을 먼저 확인합니다.

## 알려진 문제 (빌드·기능·중복)
- `src/powershell/Makefile`에 Linux(glibc) `realpath` 노출용 `-D_DEFAULT_SOURCE` 플래그가 빠져 있어 Ubuntu/WSL에서 빌드가 실패할 수 있습니다(`src/bash/Makefile`에만 반영됨).
- `src/bash/`와 `src/powershell/` 간 핵심 C 모듈 대부분이 중복되어 `system_info.c`(macOS 분기), `campus_data.c`(탐색 경로), `run.sh`(주석) 등에 수정 편차가 발생했습니다.
- `src/bash/src/executor.c`와 `src/zsh/src/executor.c`는 `fork()` 자식 `execvp()` 실패 시 `_exit()` 대신 `exit(1)`을 호출합니다(`05_개발철칙명세서.md` 3-2와 POSIX 권장 규약 간 불일치).
- `src/zsh/`는 자동 테스트가 없고, 개행 없는 EOF 오탐·단독 `&` 무시·`help`의 `map -find` 예시 불일치·데이터 파일 CRLF 미제거·`waitpid`의 `WUNTRACED | WCONTINUED` 누락이 있습니다.
- 3개 쉘의 `process.c`에서 `waitpid`/`tuk_wait_process` 실패(`ECHILD` 등) 시 해당 노드가 리스트에서 제거되지 않습니다.
- `src/bash/tests/run_tests.sh`와 `src/powershell/tests/run_tests.sh`는 인자 없이 실행하면 `unbound variable`로 종료되며, `WORK` 경로에 공백이 포함되면 `cd` 테스트가 실패합니다.
- 미사용 레거시 파일(`src/powershell/system_info.{c,h}`, `src/powershell/tuk_test.ps1`)과 추적 중인 `src/powershell/tuk_shell.exe` 바이너리가 남아 있습니다.

## 작업 규칙

1. 구현, 개선, 수정 등 작업 진행은 로컬과 원격에 브랜치/워크트리(반드시 프로젝트 폴더 `.worktrees` 밑에 만들 것) 개설 후 진행.
2. 모든 코드는 '클린아키텍처'와 'SOLID' 원칙을 절대 준수할 것. (아키텍처는 일류적 구성이어야 함.)
3. 설계상 필요한(타당한) 경우를 제외하고 중복구현을 절대 금지함.
4. advisor 및 code-review를 적극 활용해 2번 원칙과 코드 품질을 유지할 것. 리뷰는 변경 전체를 한 번에 하고, 지적 사항을 모두 고친 뒤 고친 부분만 다시 확인할 것. (600줄이 넘어가는 파일은 미준수 의심해볼 것.)
5. 작업 범위를 축소하거나 미루지 말 것. 발견한 결함은 모두 근본 수정. 새 기능은 추가하지 말고 보고.
6. 규칙은 메모리가 아닌 구조(테스트·훅·검사)로 강제할 것.
7. 해당 브랜치를 각 단계별로 커밋(커밋은 항상 원격도 함께)/푸시. (원격 레포가 없는 경우 private 레포 생성)
8. 끝나면, 전체 CI를 통과시킨 뒤 PR로 묶어 메인으로 머지 후 배포·검증. (배포 설정이 되어 있지 않으면 무시) 테스트 합격 여부를 시간·속도나 재실행에 기대지 말 것.
9. 마무리로 해당 브랜치와 워크트리를 로컬·원격 모두 제거(로컬 브랜치 폴더 포함). graphify 지식그래프 갱신.
10. 작업은 의존관계를 파악해 워크플로우 및 다중 에이전트를 활용할 것. (의미없는 대기 시간 최소화)
11. 스킬을 적절하게 활용할 것. (필수: graphify[`graphify-out`은 `.gitignore`에 추가] / 선택: hallmark, Impeccable, unslop, cloudflare/security-audit-skill)
12. 깃허브 CI 사용 금지. (배포를 위한 Caddy 정도만 허용)
13. Paseo Advisor(/paseo-advisor, [Advisor])는 사용자가 별도로 지정하지 않으면 Advisor(Claude)를 우선 사용한다. Claude 사용 불가·한도 초과·서비스 오류일 때만 동일한 요청으로 Advisor Fallback(GPT)을 한 번 호출하고 전환 사실을 알린다. 거절·취소·권한 대기 시에는 전환하지 않는다.

## 이 프로젝트에 적용할 때
- **클린 아키텍처 계층(규칙 2, 3)**: 진입·제어(`main.c`) → 유스케이스·디스패치(`commands.c`, `executor.c`, `campus.c`) → 도메인 모델·파서(`process.c`, `parser.c`, `tuk_shell.h`) → OS·외부 I/O 어댑터(`platform.c`, `system_info.c`, `campus_data.c`, `notice.c`, `history.c`, `welcome.c`). 신규 기능이나 리팩토링 시 `bash`/`powershell` 중복 로직은 공용 모듈(`src/common/`)로 추출하는 방향을 우선 검토합니다.
- **600줄 초과 파일(규칙 4)**: `src/zsh/src/campus.c` (1,008줄)가 기준을 초과하며, `src/bash/src/campus_data.c`(564줄)·`src/powershell/src/campus_data.c`(562줄)도 근접해 있어 수정 시 책임 분리를 우선 고려합니다.
- **구조적 강제 현황(규칙 6)**: 현재 로컬 강제는 `make`의 `-Wall -Wextra -std=c11`과 `src/bash`·`src/powershell`의 `tests/run_tests.sh`뿐입니다. `src/zsh` 자동 테스트, `git` 훅(`pre-commit`/`pre-push`), 정적 분석(`clang-tidy`/`cppcheck`), 600줄·중복·바이너리 커밋 차단 검사는 아직 없습니다.
- **로컬 전체 CI 및 병합 방침(규칙 8, 12)**: `.github/workflows/`가 없으므로 규칙 12와 충돌하는 워크플로는 없습니다. 로컬 전체 검증은 3개 쉘 `make clean all` + `bash`·`powershell` `tests/run_tests.sh` 통과입니다(Windows 변경 시 `Makefile.win`·`native_smoke.ps1`, Linux 변경 시 glibc 컴파일 추가 확인). 팀 공동 저장소이므로 PR 병합은 팀 합의 후 진행합니다.
- **지식그래프 및 선택 스킬(규칙 9, 11)**: 코드 변경 후 `graphify extract . --code-only && graphify cluster-only . --no-label`로 유료 API 없이 `graphify-out/`을 갱신합니다. 웹 UI가 없는 C CLI 프로젝트이므로 `hallmark`, `Impeccable`, `unslop`은 해당 없으며, 외부 실행·파서·네트워크(`notice.c`) 수정 시 `cloudflare/security-audit-skill` 등 보안 점검 스킬을 선택 적용합니다.
