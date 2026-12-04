# GitHub 주간 Trending 저장소 분석 — 2026-W48

Trending 수집: 2026-11-23 13:23:00 KST · README 보관: 2026-11-23T13:23:03.073257+09:00. 2026-12-04에 보관된 README를 읽어 작성했다. README는 수집 시점 자료이며 설치·실행이나 개별 기능은 검증하지 않았다.

README에 명시된 구성만 설명하며, 확인하지 않은 디렉터리 내부 구현은 추정하지 않는다.

## 1. backnotprop/plannotator

**목적:** 코딩 에이전트의 계획과 산출물을 사람이 검토하고 피드백하는 작업 공간이다.

**주요 기능:** 계획·명세·HTML 등에 주석을 달고 코드 변경과 PR을 검토하며 에이전트에 피드백을 전달한다. Inbox는 여러 작업의 검토 대상을 모은다.

**구성 방식:** README는 로컬 브라우저 기반 검토 화면과 에이전트별 연동을 설명한다. 이 수집본만으로 내부 모듈별 구현은 확인하지 않았다.

**활용 대상:** 에이전트가 생성한 계획과 변경을 검토하는 개발자와 팀.

**근거:** [보관된 README 원문](../collections/2026-W48-all.json) · [수집 당시 README 경로](https://raw.githubusercontent.com/backnotprop/plannotator/HEAD/README.md) · [Trending 기록](2026-W48-all.md). README 경로의 HEAD는 이후 바뀔 수 있다.

## 2. google-labs-code/stitch-skills

**목적:** Google Stitch를 코딩 에이전트의 디자인·개발 작업에 연결하는 스킬 모음이다.

**주요 기능:** 디자인 생성과 컴포넌트 제작에 필요한 스킬을 플러그인으로 설치해 사용할 수 있으며 여러 에이전트용 설치 절차를 안내한다.

**구성 방식:** README에 design·build·utilities 플러그인과 각 플러그인의 skills 폴더가 설명돼 있다. Agent Skills 형식을 따른다.

**활용 대상:** Stitch를 활용해 화면을 설계하거나 UI 구현을 돕는 개발자.

**근거:** [보관된 README 원문](../collections/2026-W48-all.json) · [수집 당시 README 경로](https://raw.githubusercontent.com/google-labs-code/stitch-skills/HEAD/README.md) · [Trending 기록](2026-W48-all.md). README 경로의 HEAD는 이후 바뀔 수 있다.

## 3. GoogleChrome/modern-web-guidance-src

**목적:** 에이전트가 최신 웹 플랫폼 기능과 호환성 정보를 활용하도록 돕는 가이드의 원본 저장소이다.

**주요 기능:** 가이드 검색·조회와 오래된 코드 패턴 스캔을 제공하고 가이드 작성·평가 방법을 문서화한다.

**구성 방식:** README는 배포용 modern-web-guidance와 이 원본 저장소를 구분하며 CLI와 가이드 작성·평가 구성을 설명한다.

**활용 대상:** 웹 플랫폼을 대상으로 에이전트 지침을 작성하거나 웹 코드를 현대화하는 개발자.

**근거:** [보관된 README 원문](../collections/2026-W48-all.json) · [수집 당시 README 경로](https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance-src/HEAD/README.md) · [Trending 기록](2026-W48-all.md). README 경로의 HEAD는 이후 바뀔 수 있다.

## 4. alibaba/open-code-review

**목적:** 코드 변경을 체계적으로 검토하도록 결정적 처리와 AI 에이전트를 결합한 도구이다.

**주요 기능:** 변경 파일을 묶어 검토하고 CLI로 작업 공간·커밋·브랜치 범위 또는 전체 파일을 검사할 수 있다. 호스트 에이전트에 검토를 위임하는 방식도 설명한다.

**구성 방식:** README는 파일 선택과 규칙 처리 같은 결정적 파이프라인과 에이전트의 판단을 구분하며 ocr CLI 및 스킬 연동을 제시한다.

**활용 대상:** 코드 리뷰의 범위와 절차를 자동화하려는 개발팀.

**근거:** [보관된 README 원문](../collections/2026-W48-all.json) · [수집 당시 README 경로](https://raw.githubusercontent.com/alibaba/open-code-review/HEAD/README.md) · [Trending 기록](2026-W48-all.md). README 경로의 HEAD는 이후 바뀔 수 있다.

## 5. mvanhorn/last30days-skill

**목적:** 최근 30일의 여러 공개 자료를 수집해 에이전트가 주제별 브리핑을 작성하도록 돕는 스킬이다.

**주요 기능:** Reddit·Hacker News·GitHub 등 여러 출처를 검색하고 반응 지표를 활용해 자료를 정리하며 추가 출처 연결을 안내한다.

**구성 방식:** README는 skills/last30days/SKILL.md를 실행 지침의 기준으로 지정하고 검색 결과를 에이전트가 종합하는 파이프라인을 설명한다.

**활용 대상:** 최근 커뮤니티 반응과 논의를 조사하는 사용자. 검색 결과의 대표성은 별도 검토가 필요하다.

**근거:** [보관된 README 원문](../collections/2026-W48-all.json) · [수집 당시 README 경로](https://raw.githubusercontent.com/mvanhorn/last30days-skill/HEAD/README.md) · [Trending 기록](2026-W48-all.md). README 경로의 HEAD는 이후 바뀔 수 있다.
