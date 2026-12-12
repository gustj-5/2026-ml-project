# 학생 시험 성적 예측 및 주요 영향 요인 분석

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustj-5/2026-ml-project/blob/main/student_score_prediction.ipynb)

학습 습관·환경 변수 19개로 학생의 시험 점수(`Exam_Score`)를 예측하고, 성적에 가장 큰 영향을 주는 요인을 분석하는 회귀 프로젝트입니다.

## 1. 문제 정의

- **목표**: 학습 습관·환경 변수로 시험 점수를 예측하고, 성적에 가장 큰 영향을 주는 요인을 찾는다.
- **활용**: 성적 부진 위험 학생을 조기에 파악하고, 학생이 직접 바꿀 수 있는 요인 중심의 학습 지도 방향을 제시한다.
- **문제 유형**: 회귀(Regression)
- **평가 지표**: MAE, RMSE, R²

## 2. 데이터

- 출처: Kaggle *Student Performance Factors*
- 규모: 6,607행 × 20열 (입력 변수 19개 + 타깃 `Exam_Score`)
- 수치형 6개: 공부 시간, 출석률, 수면 시간, 이전 성적, 과외 횟수, 신체 활동
- 범주형 13개: 부모 관여도, 학습자원 접근성, 동기 수준, 가족 소득, 교사 수준, 학교 유형, 또래 영향 등

## 3. 폴더 구조

```
2026-ml-project/
├── student_score_prediction.ipynb   # 전체 코드 (Colab 기준)
├── data/
│   └── StudentPerformanceFactors.csv
└── README.md
```

## 4. 실행 방법 (Google Colab)

1. 위의 **Open In Colab** 버튼을 클릭합니다.
   - 버튼이 안 될 경우: [Google Colab](https://colab.research.google.com/) → **파일 → 노트북 열기 → GitHub** 탭에 `https://github.com/gustj-5/2026-ml-project`를 입력하고 `student_score_prediction.ipynb`를 선택합니다.
2. 상단 메뉴 **런타임 → 모두 실행**을 누릅니다.
3. 별도 설정은 필요 없습니다.
   - 첫 셀에서 CatBoost가 자동으로 설치됩니다.
   - 데이터는 이 저장소의 `data/StudentPerformanceFactors.csv`를 GitHub 주소로 자동으로 불러옵니다. 파일을 따로 업로드할 필요가 없습니다.

## 5. 해결 과정

1. **EDA**: 결측치(3개 변수, 67~90건), 타깃 분포, IQR 기준 이상치 확인
2. **이상치**: 현실적으로 가능한 값이며, 타깃 극단값을 제거하면 성능이 부풀려지므로 모두 유지
3. **전처리**: 학습/테스트 7:3 분할 → 학습 데이터 최빈값으로 결측치 대체(데이터 누수 방지) → 원-핫 인코딩(`drop_first=True`, 가장 낮은 단계가 기준 범주)
4. **모델 비교**: Linear Regression, Random Forest, CatBoost를 테스트셋과 5-fold 교차검증으로 비교
5. **해석**: 선형회귀 계수, 원래 변수 단위의 순열 중요도(CatBoost와 교차 확인), 잔차 분석
6. **추가 실험**: 이전 성적(`Previous_Scores`)을 제외하고 예측

## 6. 결과

| 모델 | MAE | RMSE | R² (테스트) | R² (5-fold CV) |
|---|---|---|---|---|
| **Linear Regression** | **0.453** | **1.764** | **0.774** | **0.717 ± 0.085** |
| CatBoost | 0.645 | 1.874 | 0.744 | 0.678 ± 0.074 |
| Random Forest | 1.176 | 2.171 | 0.657 | 0.600 ± 0.068 |

- **최종 모델은 Linear Regression**: 테스트셋과 교차검증 모두 1위. 성적과 요인의 관계가 대체로 선형적이다.
- **주요 영향 요인**: 출석률(0.766)과 공부 시간(0.468)이 3위 이하 요인보다 6~10배 중요하다. 선형회귀와 CatBoost의 상위 7개 순위가 동일하다.
- **잔차 분석**: 테스트 학생의 98.3%가 오차 1점 이내로 예측된다. 다만 0.6%(11명)의 극단적 고득점자에서 17~28점의 큰 오차가 발생해 RMSE와 R²를 낮춘다.
- **이전 성적 제외**: R²가 0.774 → 0.742로 소폭만 하락해, 현재의 학습 행동만으로도 예측력이 유지된다.

## 7. 결론

- 시험 성적은 **출석률과 공부 시간**, 즉 학생이 직접 바꿀 수 있는 요인에 가장 크게 좌우된다.
- 출석 관리를 학습 지도의 최우선 방향으로 삼고, 출석률이 낮은 학생을 조기 관리 대상으로 선정할 수 있다.
- **한계**: 극단적 고득점자는 기존 변수로 설명되지 않으며, 하이퍼파라미터 튜닝은 수행하지 않았다.
