# 학생 시험 성적 예측 및 주요 영향 요인 분석

학습 습관·환경 변수 19개로 학생의 시험 점수(`Exam_Score`)를 예측하고, 성적에 가장 큰 영향을 주는 요인을 분석하는 회귀 프로젝트입니다.

- **데이터**: Kaggle *Student Performance Factors* (6,607행 × 20열)
- **모델**: Linear Regression(최종), Random Forest, CatBoost
- **평가 지표**: MAE, RMSE, R² (테스트셋 + 5-fold 교차검증)

## 폴더 구조

```
├── student_score_prediction.ipynb   # 전체 코드 (Colab 기준)
├── data/
│   └── StudentPerformanceFactors.csv
└── README.md
```

## 실행 방법 (Google Colab)

1. [Google Colab](https://colab.research.google.com/)에 접속합니다.
2. **파일 → 노트북 열기 → GitHub** 탭에서 아래 주소를 입력하고 `student_score_prediction.ipynb`를 엽니다.
   ```
   https://github.com/<GitHub아이디>/<저장소이름>
   ```
3. 상단 메뉴 **런타임 → 모두 실행**을 누릅니다.
   - 첫 셀에서 CatBoost가 자동 설치됩니다.
   - 데이터는 `데이터 불러오기` 셀에서 이 저장소의 `data/StudentPerformanceFactors.csv`를 GitHub 주소로 자동으로 불러오므로, 파일을 따로 업로드할 필요가 없습니다.
4. 전체 실행 시간은 약 1~2분입니다.

## 분석 과정

1. EDA: 결측치, 타깃 분포, 이상치 확인
2. 전처리: 학습/테스트 분할(7:3) → 학습 데이터 최빈값으로 결측치 대체 → 원-핫 인코딩(`drop_first=True`)
3. 모델 비교: 테스트셋 성능 + 5-fold 교차검증
4. 결과 해석: 선형회귀 계수, 순열 중요도(CatBoost와 교차 확인), 실제값 vs 예측값, 잔차 분석
5. 추가 실험: 이전 성적(`Previous_Scores`)을 제외하고 통제 가능한 요인만으로 예측
