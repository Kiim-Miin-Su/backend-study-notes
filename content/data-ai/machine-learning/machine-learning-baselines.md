---
publish: true
title: "머신러닝 분류 실험의 기준선 만들기"
---

# 머신러닝 분류 실험의 기준선 만들기

분류 모델을 비교하기 전에 입력 특성, 레이블, 평가 지표를 고정합니다. 데이터는 훈련과 평가용으로 먼저 나누고, 결측값 보정이나 스케일링 단계는 훈련 데이터에서 학습한 뒤 평가 데이터에 적용합니다. [scikit-learn의 데이터 누수 설명](https://scikit-learn.org/stable/common_pitfalls.html)

퍼셉트론은 분류가 틀린 샘플을 기준으로 가중치를 조정합니다. Adaline은 연속 출력을 바탕으로 오차를 줄이는 형태입니다. 로지스틱 회귀를 간단한 기준선으로 잡은 뒤 특징 스케일과 규제를 바꾸거나 결정 트리 같은 모델과 비교할 수 있습니다.

평가 데이터에서 점수가 낮을 때는 전체 정확도와 함께 어떤 클래스를 자주 혼동하는지도 확인합니다. PCA로 차원을 줄였다면 투영을 학습한 데이터, 보존한 분산 비율, 분류 결과의 변화를 기록합니다.

## 관련 글

- [Python으로 결측값과 표 결합을 점검하기](../datasets/python-pandas-and-statistics.md)
- [영상에서 밝기 분포와 물체의 경계 찾기](image-thresholding-and-edges.md)
- [모델 변경과 LLM 서비스 운영에서 추적할 것](../llm/model-lifecycle-and-llm-operations.md)
- [백엔드와 AI 학습 순서를 실습 결과로 정하기](../../foundations/study-tools/study-paths-and-source-review.md)
