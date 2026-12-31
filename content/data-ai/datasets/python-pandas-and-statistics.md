---
publish: true
title: "Python으로 결측값과 표 결합을 점검하기"
---

# Python으로 결측값과 표 결합을 점검하기

분석에서 원본 데이터를 먼저 보존하고, Python으로 결측값 처리와 표 결합을 재현합니다. 리스트나 딕셔너리로 작은 사례를 만든 뒤 pandas에서 같은 작업을 하면, 예상한 행의 개수가 그대로 나오는지 확인하기 좋습니다.

| 작업 | 중요한 결정 |
| --- | --- |
| 결측값 처리 | 원인과 분포를 확인하고 제외, 대치, 별도 표시 중 선택 |
| 이상값 탐색 | 먼저 분포와 입력 오류를 살피고 제거 근거를 기록 |
| 표준 점수 계산 | 평균과 표준편차의 기준 데이터 및 `ddof` 규칙 확인 |
| 표 결합 | 결합 키, 남길 행, 키 중복으로 행이 늘어나는지 예측 |

예를 들어 거래 목록에 고객 정보를 붙이는 경우 `how="left"`를 고르면 거래 목록의 행을 보존하면서 매칭되지 않은 고객을 찾을 수 있습니다. 고객 쪽 키가 유일해야 한다면 `validate="many_to_one"`으로 가정을 검사합니다. [pandas.merge 문서](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)

## 관련 글

- [관계형 모델의 키와 SQL 조회 순서](sql-and-relational-models.md)
- [머신러닝 분류 실험의 기준선 만들기](../machine-learning/machine-learning-baselines.md)
