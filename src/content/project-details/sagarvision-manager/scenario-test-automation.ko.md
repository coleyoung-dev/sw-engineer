수술 단계 전체를 사람이 직접 눌러 확인하면 한 번에 수 분이 걸리고, 같은 확인을 버전이 바뀔 때마다 반복해야 합니다. 사내 AR 시뮬레이터와 C++ 서버로 시나리오를 자동 실행하는 Python 러너를 만들고, WPF 도구에서 실행해 결과를 Google 시트에 기록하도록 했습니다.

## 시나리오 구성과 선택 실행

![시뮬레이터 시나리오 테스트 설정 화면](images_videos/sagarvision-manager/scenario-test.png)

- 수술 데이터 파일과 시나리오(YAML)를 골라 목록에 추가하고, 같은 시나리오를 다른 데이터로 여러 번 추가할 수 있게 했습니다.
- 체크한 시나리오를 순서대로 실행하고 반복 횟수만큼 되풀이하며, 실행마다 시뮬레이터와 서버를 정리하도록 했습니다.
- 실행 전에는 Validation 창에서 Python 버전, 필수 패키지, 사용할 포트, Claude CLI 인증 상태 같은 실행 환경을 미리 점검하게 했습니다.

![시나리오 실행 진행 화면](images_videos/sagarvision-manager/scenario-run.png)

실행 중에는 현재 단계와 전체 단계 대비 진행률, 단계별 OK · WARN · TIMEOUT · FAIL 개수를 실시간으로 보여 줍니다.

## 결과 기록

실행이 끝나면 결과를 시트에 한 행씩 기록하고, 실패와 이상 항목은 별도 탭에 한 건씩 남겨 Test ID로 연결했습니다. 판정 기준은 "자동화 기반·시나리오 러너와 판정 설계" 사례에 정리했습니다.

| Test ID | Mode | Side | Duration | Result | Failure Point | Anomalies |
|---|---|---|---|---|---|---|
| image_full_20261125_165833 | Image | LT | 3:24 | 통과 | – | 없음 |
| imageless_20261125_174108 | Imageless | LT | 2:34 | 통과 | – | 없음 |
| imageless_20261125_170200 | Imageless | LT | 0:14 | 중지 | Landmark 진입 중 중지 | 없음 |

위 표는 실제 기록에서 데이터 파일 경로와 메모 열을 뺀 예시입니다.
