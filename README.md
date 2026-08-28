# Learning Archive

Learning Archive는 머신러닝, 데이터 분석, 자료구조·알고리즘, 데이터베이스를 학습하며 작성한 Notebook과 실습 코드를 정리한 Repository입니다.

이 저장소는 대표 Portfolio Project가 아니라 학습 과정과 기술 탐색 기록을 보존하는 Archive입니다. 과거 실습 코드를 최신 문법이나 하나의 공통 실행 환경으로 전면 수정하지 않았습니다.

## 학습 분야

| 영역 | 내용 |
| --- | --- |
| `machine-learning/` | Classification, Regression, Clustering, Deep Learning, Transformer와 생성 모델 실습 |
| `data-analysis/` | EDA, 통계 분석, 시각화, 시계열, pandas 실습 |
| `algorithms/` | Stack, Queue, Sorting, 시간복잡도, AES 실습 |
| `database/` | EER 모델링, SQL, 데이터 생성 실습 |

## Repository Structure

```text
learning-archive/
├── machine-learning/
│   └── datasets/
│       └── auto-mpg.csv
├── data-analysis/
├── algorithms/
├── database/
├── .gitignore
└── README.md
```

## 주요 학습 내용

- 지도·비지도 학습과 모델 평가
- Pandas 기반 데이터 탐색, 통계와 시각화
- 기본 자료구조와 정렬·시간복잡도 구현
- 관계형 데이터베이스 모델링과 SQL 작성

## 실행 및 재현성 안내

Notebook마다 작성 시점, 라이브러리 버전, 외부 데이터 경로가 다릅니다. 따라서 정확한 공통 실행 환경을 추정한 `requirements.txt`는 제공하지 않습니다.

일부 과거 Notebook은 Colab 또는 로컬 환경의 외부 데이터 경로를 참조합니다. 이 Archive는 학습 기록 보존을 우선하므로, Repository 전체의 완전한 재현성을 보장하지 않습니다.

## Data / License 안내

`machine-learning/datasets/auto-mpg.csv`는 [UCI Auto MPG 데이터셋](https://archive.ics.uci.edu/dataset/9/auto+mpg)을 기반으로 하며, UCI가 명시한 CC BY 4.0 조건을 따릅니다.

그 외 실습 CSV는 파일 자체에 원 출처와 재배포 권한이 충분히 기록되어 있지 않아 Repository에서 제외했습니다. 일부 Notebook은 제외된 데이터나 외부 파일을 참조할 수 있으며, 원본 데이터는 출처 제공자의 조건을 확인한 뒤 직접 받아 사용해야 합니다.

## 대표 프로젝트 안내

대표 프로젝트는 별도 Repository로 관리합니다.

- [Teametry](https://github.com/dfklsna/teametry)
- [Petcare](https://github.com/dfklsna/petcare)
- [Global Weather Dashboard](https://github.com/dfklsna/global-weather-dashboard)

## Author

Personal learning archive maintained separately from representative portfolio projects.
