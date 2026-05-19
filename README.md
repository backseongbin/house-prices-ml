# 🏠 House Prices 예측 ML 프로젝트

## 프로젝트 소개
캐글 House Prices 대회에서 집 데이터를 분석해 집값을 예측하는 머신러닝 프로젝트입니다.

## 사용 기술
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost, LightGBM

## 주요 과정
1. 데이터 탐색 및 결측값 처리
2. LabelEncoder로 문자형 변환
3. 로그 변환으로 집값 분포 정규화
4. 피처 중요도 분석
5. GridSearchCV로 파라미터 튜닝
6. 앙상블 (XGBoost + LightGBM)
7. 캐글 리더보드 제출

## 결과
| 모델 | RMSLE |
|------|-------|
| 기본 XGBoost | 0.138 |
| 로그 변환 | 0.136 |
| 앙상블 | 0.136 |
| 캐글 제출 | **0.137** |
