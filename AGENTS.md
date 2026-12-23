# AI Agent Instructions

## Repository purpose

이 저장소는 CSAP 신청자료, 자산관리대장, 인증유형별 보안운영명세서, 취약점 점검 가이드, 인증서 변경·재발급 및 이용자정보 유출 신고 안내를 제공한다.

## Start here

1. 저장소 범위와 주요 경로는 `README.md`에서 확인한다.
2. 공식 게시물, 법령과 원문 무결성 정보는 `SOURCES.md`에서 확인한다.
3. 질문 주제에 맞는 하위 폴더의 Markdown을 우선 검색한다.

## Repository map

- `application/converted/`: 신청자료 Markdown 변환본
- `application/converted/02. 자산관리대장/`: 자산 유형별 작성 항목과 예시
- `application/converted/03. 보안운영명세서/`: 인증유형별 적용 통제문서
- `application/converted/04. 사후 서면평가 증적 제출 목록/`: 유형별 제출 증적
- `vulnerability/`: 취약점 점검 가이드 Markdown과 구조화 JSON
- `certificate-change/`: 인증서 변경·재발급 안내
- `incident-report/`: 이용자정보 유출 신고 Markdown 양식

## Source of truth

- 이 저장소의 Markdown은 공식 자료를 검색·작성하기 쉽게 변환한 프로젝트 산출물이다.
- 제출과 평가에는 `SOURCES.md`가 연결하는 최신 공식 게시물·법령·원문을 우선한다.
- 보안운영명세서의 통제 내용은 `csaprepo/controls`의 대응 Markdown을 기준으로 비교한다.
- 취약점 가이드 JSON의 구조는 `csaprepo/schemas/vulnerability-guide.schema.json`을 따른다.

## Reading and answering guidance

- 파일명과 제목을 `rg`로 먼저 검색하고, 대상 독자·인증유형·자료 종류에 맞는 경로를 선택한다.
- 신청유형과 인증등급을 먼저 확인한 뒤 해당 폴더만 사용한다.
- 양식의 입력 항목과 예시를 공식 요구사항으로 혼동하지 않는다.
- 사용자 답변에는 가장 구체적인 Markdown 경로와 공식 출처를 함께 제시한다.
- 취약점 설명에는 Markdown을 사용하고, 전체 항목 필터링·자동 검증에는 JSON을 사용한다.
- 확인된 내용, 누락된 증거와 해석을 구분하고 문서에 없는 평가결론이나 적합 여부를 추론하지 않는다.

## Editing guardrails

- 인증유형별 운영명세서에는 실제 적용되는 통제문서만 둔다.
- `controls`에서 가져온 통제문서의 번호와 내용을 임의로 수정하지 않는다.
- 신고서와 신청 양식은 사람이 작성할 수 있는 Markdown 형태를 유지한다.
- 공식 내용이나 양식 구조를 바꾸는 작업은 대상 경로, 출처와 파급범위를 먼저 제시하고 사용자의 명시적 요청을 확인한다.
- `controls`에서 파생된 내용은 장기 수정이 필요하면 상위 저장소에서 먼저 수정하고 다시 동기화한다.
- Markdown과 JSON이 함께 있는 취약점 자료는 같은 변경에서 의미가 일치하도록 유지한다.
- 검증을 통과시키기 위해 문서나 JSON 내용을 임의로 완화하지 않는다. 불일치의 원인을 먼저 보고한다.
- 기존 작업 트리의 관련 없는 사용자 변경사항을 보존한다.

## Instruction scope

- 이 파일에는 지속적으로 적용되는 저장소 전체 규칙만 유지한다.
- 생성·동기화 절차가 길어지면 스크립트나 별도 운영 문서로 관리한다.
- 하위 폴더의 `AGENTS.md`가 더 구체적인 지침을 제공하면 가까운 지침을 우선한다.

## Validation

- 운영명세서의 파일 수, 통제번호와 인증유형 적용범위를 확인한다.
- 대응되는 `controls` 문서와 해시 또는 주요 내용을 비교한다.
- 취약점 JSON 전체를 대응 스키마로 검증한다.
- Markdown 링크와 양식 구조를 확인한다.
- 의도하지 않은 생성 파일이 없는지 확인한다.
- 변경 후 `git diff --check`와 `git status --short`를 확인한다.
