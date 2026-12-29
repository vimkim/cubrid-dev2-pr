<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="cubrid-dev2-pr: dev2 팀원 PR을 CLI, JSON, TUI로 추적하는 도구">
  </picture>
</p>

<p align="center"><a href="./README.md">English</a> · <strong>한국어</strong></p>

`cubrid-dev2-pr`는 `CUBRID/cubrid` 저장소에 열린 dev2 팀원 PR을 모아 승인 진행률, 직접 리뷰 요청 여부, 내 최신 리뷰 상태, 생성일, 상세 화면을 보여 주는 CLI/TUI 도구입니다. GitHub 조회와 인증은 모두 GitHub CLI(`gh`)에 위임합니다.

새 머신(Rocky 8, RHEL, Ubuntu, macOS) 설치 절차는 [docs/INSTALL.md](docs/INSTALL.md)에, 추가 한국어 사용 안내는 [docs/USAGE.ko.md](docs/USAGE.ko.md)에 있습니다.

## 동작 방식

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="cubrid-dev2-pr 동작 흐름: TOML 설정 로드, gh pr list 조회, 승인 수 계산, 테이블·JSON·Textual TUI 출력">
  </picture>
</p>

`cubrid-dev2-pr`는 첫 실행 시 `~/.config/cubrid-dev2-pr/config.toml`을 자동 생성하고 읽은 뒤 CLI 플래그로 덮어씁니다. TOML 오류가 있거나 `gh` 인증이 안 되어 있으면 코드 `1`로 종료합니다. 서버 측 `created:>=`와 `--limit` 조건으로 `gh pr list`를 호출하고 팀원 목록, draft 여부, `--requested-only` 조건을 걸러 최신 리뷰 기준 승인 수를 계산합니다. 결과는 Rich 테이블, `--json` 배열, Enter 시 본문을 지연 조회하는 Textual TUI로 출력합니다.

## 빠른 시작

[`uv`](https://docs.astral.sh/uv/)(Python 3.11+ 자동 제공)와 `gh auth status`로 인증된 [`gh`](https://cli.github.com/)가 필요합니다.

```sh
# from a local clone
uv tool install .

# or straight from GitHub
uv tool install git+https://github.com/vimkim/cubrid-dev2-pr.git
```

## 미리보기

![열린 CUBRID 팀원 PR을 승인 비율과 리뷰어 상태가 담긴 컬러 테이블로 보여 주는 cubrid-dev2-pr 화면](./docs/images/screenshot.svg)

## 사용법 및 설정

```sh
cubrid-dev2-pr                      # open teammate PRs as a colored table
cubrid-dev2-pr --drafts             # include draft PRs
cubrid-dev2-pr --repo CUBRID/cubrid
cubrid-dev2-pr --reviewer vimkim
cubrid-dev2-pr --limit 300
cubrid-dev2-pr --since-months 6     # only PRs opened in the last 6 months
cubrid-dev2-pr --since-months 0     # no time bound (all open PRs)
cubrid-dev2-pr --requested-only     # only direct requests to the configured reviewer
cubrid-dev2-pr --json               # stable machine-readable rows
cubrid-dev2-pr --json --requested-only
cubrid-dev2-pr --tui                # interactive Textual UI
```

`--requested-only`는 테이블, TUI, JSON 모드 모두와 함께 쓸 수 있습니다. `--json`은 PR 식별·표시 필드, 승인 수, 직접 요청 여부, 설정된 리뷰어의 최신 상태를 배열로 출력합니다. `--json`과 `--tui`는 함께 지정할 수 없습니다.

TUI 조작: 위/아래 화살표로 행을 옮기고 Enter로 상세 화면(본문을 필요할 때 가져와 Markdown으로 렌더링)을 엽니다. Esc로 목록에 돌아가고 `q` 또는 Ctrl-C로 종료합니다.

### 승인 계산 규칙

- **APPROVALS** (`approved / pool`): 각 리뷰어의 최신 리뷰 하나만 반영합니다. 분자는 최신 상태가 `APPROVED`인 서로 다른 리뷰어 수이고, 분모는 최신 리뷰 작성자와 미처리 리뷰 요청자를 합친 중복 제거 인원(봇과 비팀원 포함)입니다. 예를 들어 승인자 3명에 다른 리뷰어/요청자 6명이 있으면 `3/9`로 표시합니다. 승인했다가 나중에 변경 요청을 남기면 승인 수에서 빠집니다.
- **MY REVIEW**: 설정된 리뷰어의 최신 상태를 `APPROVED`, `CHANGES_REQUESTED`, `commented only`, `not reviewed`, `self-authored` 중 하나로 표시합니다. 대상 계정은 `--reviewer` 또는 설정 파일의 `reviewer`로 바꿉니다.
- **REQUESTED**: 설정된 리뷰어 계정으로 직접 리뷰 요청(`User`)이 걸려 있을 때만 `yes`를 표시합니다. 팀 요청은 제외합니다.

### 설정

첫 실행 시 `$XDG_CONFIG_HOME`을 따르는 `~/.config/cubrid-dev2-pr/config.toml`이 dev2 팀원 목록으로 자동 생성됩니다. CLI 플래그는 설정 파일 값보다 우선합니다.

```toml
teammates    = ["hgryoo", "hornetmj", "hyahong", "vimkim", "..."]
reviewer     = "vimkim"       # change to your own login
repo         = "CUBRID/cubrid"
limit        = 300            # max PRs fetched by `gh pr list`
since_months = 3             # only PRs opened in the last N months; 0 = no bound
```

`limit`과 `since_months`는 `gh` 호출 시 서버 측(`--limit` 및 `created:>=<cutoff> sort:created-desc`)에 적용되므로, 기간으로 먼저 범위를 좁힌 뒤 최신 PR부터 `limit`개까지 남깁니다.

## 개발 및 라이선스

```sh
uv sync          # create .venv, install runtime + dev deps
just check       # lint + format check + mypy (strict) + pytest
just run         # run the CLI from the local venv
just --choose    # pick a recipe interactively
just --list      # list all recipes
```

`just`가 없다면 `uv run ruff check`, `uv run ruff format`, `uv run mypy`, `uv run pytest`, `uv run cubrid-dev2-pr`를 직접 실행하세요. Rich 터미널 캡처는 `just screenshot`(행 수 제한은 `just screenshot 12`)으로 다시 만듭니다. 설계 메모는 [PLAN.md](PLAN.md)에 있습니다.

다이어그램 원본은 `assets/readme/source/how-it-works.json`에 있으며 Archify(`finalize` + `export-svg.mjs`)로 라이트/다크 SVG를 다시 생성합니다.

`pyproject.toml`에 MIT 라이선스가 명시되어 있으며 별도의 `LICENSE` 파일은 저장소에 없습니다.
