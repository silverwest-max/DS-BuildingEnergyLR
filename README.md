# 건물 냉난방 효율 분석 (선형회귀)

본 프로젝트는 건물 냉난방 효율을 선형회귀 모델을 통해 분석한 결과를 정리한 것입니다.  
데이터 EDA, 변수 선택, 모델링 결과 및 시각화를 포함합니다.

---

## 목차

### 1. EDA (Exploratory Data Analysis)
- 데이터 개수 확인
- Raw 데이터 확인
- Column 의미 탐색
- Describe 확인
- 히스토그램 확인
- 상관계수에 대한 Heatmap

### 2. EDA를 통한 유효 변수 선정
- 창문 관련 변수 선택
- X6 방향 변수의 제거
- 건물 관련 변수 선택

### 3. 모델링 결과
- 선형회귀 모델 train
- 선형회귀 모델 test
- 선형회귀 모델 결과표
- 최종 모델에 대한 산점도 결과

---

## 분석 보고서

전체 분석 보고서는 [PDF 파일](./BuildingEnergyAnalysis.pdf)에서 확인 가능합니다.

---

## 사용법

1. Jupyter Notebook 파일 실행: `BuildingEnergy_LR.ipynb`
2. 필요 라이브러리 설치:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
