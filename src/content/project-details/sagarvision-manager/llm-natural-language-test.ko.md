시나리오 YAML은 정해진 흐름을 반복 확인하기에는 좋지만, undo · reset · 뒤로 가기를 섞은 다양한 조작을 매번 새로 작성하기는 어렵습니다. 그래서 자동화 기능을 도구로 제공하는 MCP 서버를 만들고, 문장으로 쓴 시나리오를 Claude Code가 이 도구 호출로 나눠 실행하는 LLM 자연어 테스트를 만들었습니다.

## 실행 구성

![LLM 자연어 테스트 화면](images_videos/sagarvision-manager/llm-test.png)

WPF 도구가 Claude Code CLI를 헤드리스(`claude -p`)로 실행하고, MCP 설정과 실행 규칙(시작, 실패 시 중단, 정리, 결과 판정)을 자동으로 붙여 넘깁니다.

## 시나리오 자동 생성

![Claude가 생성한 테스트 시나리오](images_videos/sagarvision-manager/llm-generated-case.png)

Claude가 MCP 서버의 도구 목록과 설명을 읽고, 그 도구로 실행할 수 있는 시나리오를 원하는 개수만큼 무작위로 작성합니다. 생성된 케이스는 고쳐서 실행하거나, 여러 개를 골라 순서대로 실행할 수 있습니다.

## 실행 과정과 판정

![LLM 테스트 도구 호출 진행 화면](images_videos/sagarvision-manager/llm-run.png)

실행 중에는 Claude의 도구 호출을 한 줄씩 보여 주고, 각 호출의 성공 여부와 걸린 시간을 표시합니다.

Claude가 스스로 내린 PASS · FAIL만 믿지 않고, 실제 도구 호출 기록과 대조해 최종 판정을 다시 계산했습니다.

- 일부러 유도한 실패와 도구를 잘못 부른 실수를 빼고, 예상하지 못한 실패가 없으면 통과, 있으면 실패로 판정합니다. Claude의 판정과 호출 기록이 서로 맞지 않으면 "확인 필요"로 분류해 사람이 검토하게 했습니다.
- 환경 준비 단계에서만 실패한 경우는 앱 문제와 섞이지 않도록 "환경 문제"로 따로 분류했습니다.

## 결과 기록

| Test ID | Mode | Duration | Result | Reached Sections | Claude Verdict | Tools (OK/Total) |
|---|---|---|---|---|---|---|
| llm_20261125_153908 | Imageless | 5:27 | 통과 | 셋업 ✓ → Landmark ✓ → Planning ✓ → Gap ✓ → Resection ✓ | PASS | 65/65 |
| llm_20261125_152458 | Imageless | 4:56 | 실패 | 셋업 ✓ → Landmark ✓ → Planning ✗ | FAIL | 54/55 |
| llm_20261125_180550 | Image | 2:29 | 확인 필요 | 셋업 ✓ → Landmark ✓ | FAIL | 15/15 |

테스트 1회를 시트의 1행으로 기록하고, 시나리오와 응답, 도구 호출 전체 원문은 실행마다 JSON 파일로 남겨 다시 확인할 수 있게 했습니다.

2026년 11월 25일 하루 동안 38회를 실행했습니다. 초기 실패 6회는 앱이 아니라 테스트 지시문과 도구 호출 쪽 문제였고, 이를 고친 뒤 이어진 30회에서는 실패가 없었습니다(통과 26회, 확인 필요 4회).

위 표는 실제 기록에서 데이터 파일 경로와 긴 텍스트 열을 뺀 예시입니다.
