# Threads 1,000 팔로워 스킬

Threads 계정 [@all_techinfo](https://www.threads.com/@all_techinfo)를 AI로 팔로워 1,000명까지 키우고, 확인된 방법을 다시 쓸 수 있는 스킬로 만드는 작업실이에요. 만드는 과정도 Threads에 공개 기록해요.

> 과정까지 모두 공개하는 저장소예요. 아직 시험 중인 방법이라 성장을 보장하지 않아요.

## 지금 위치 (2026-12-26)
- 출발점 0명, 지금 97명, 목표 1,000명 (진행률 약 10%, 12/26 09:50)
- 처음부터 AI로 운영해서 0명부터 세요. 남아 있는 첫 측정은 11/26의 19명이고, 그 전은 측정 기록이 없어요.
- 새 실험 4일차. 성장기 연재를 하루 1편 올리고 있어요.
- 다음: 12/30에 7일 결과를 정리해요. 자세한 계획은 [PLAN.md](PLAN.md)에 있어요.

## 역할
| 누가 | 하는 일 |
|---|---|
| Claude 프로젝트 | 스킬 설계와 로직, SKILL.md, 실험 가설, 글쓰기 규칙 |
| Muse | Threads 실데이터 수집, 성과 분석, 발행 후보 준비, 일일 로그 |
| Claude Code (SNS 담당) | 승인된 글 발행 |
| 운영자 | 최종 승인, 방향 결정 |

발행, 댓글, 팔로우 같은 외부 행동은 운영자가 승인한 뒤에만 해요. 예외로, 새내기 댓글과 팔로우(하루 한도 안에서)와 먼저 답해 준 사람에게 다는 답글은 Claude가 자동으로 해요.

## 하루 루프
1. **수집**: Muse가 전날 성과와 오늘 뜨는 AI 글을 `logs/`와 `data/`에 기록해요.
2. **후보**: Muse가 오늘의 글 후보를 `queue.md`에 올려요. 남의 글에 달 댓글 후보는 파일에 올리지 않고 운영자와의 대화에서 승인받아요.
3. **승인과 발행**: 운영자가 승인하면 Claude Code가 발행하고, Muse가 결과를 로그에 남겨요.
4. **갱신**: Claude 프로젝트가 저장소를 읽고 `SKILL.md`와 `PLAN.md`를 고쳐요.
5. **공개 기록**: 이 과정을 Threads에 올려요 (build in public).

자세한 규칙은 [PIPELINE.md](PIPELINE.md)에 있어요.

## 파일
| 파일 | 내용 | 주로 쓰는 쪽 |
|---|---|---|
| [SKILL.md](SKILL.md) | 스킬 본문 초안. 어떤 일에 어떤 세부 스킬을 쓰는지 | Claude |
| `skills/` | 세부 스킬 7개 | Claude |
| [rules.md](rules.md) | 이 계정의 글 규칙 초안 | Claude |
| [PLAN.md](PLAN.md) | 현재 계획과 다음 실험 | Claude |
| [PIPELINE.md](PIPELINE.md) | Muse × Claude 협업 규칙 | Claude |
| [experiments.md](experiments.md) | 가설, 실행, 결과, 결론 | Claude, 결과 숫자는 Muse |
| `logs/` | 일일 실행과 성과 로그 | Muse |
| [data/metrics.csv](data/metrics.csv) | 날짜별 숫자 | Muse |
| [queue.md](queue.md) | 승인을 기다리는 글 | Muse |
| [decisions.md](decisions.md) | 결정과 이유 | Claude |
