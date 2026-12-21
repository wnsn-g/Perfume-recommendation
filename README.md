# Sillage — 향수 추천 알고리즘

![Sillage 홈 화면](docs/sillage-home.png)

**Sillage**는 향수 32,545종의 향 계열(accord)과 원료(note) 데이터를 벡터로 바꾸고,
코사인 유사도로 "향이 비슷한 향수"를 찾아 주는 콘텐츠 기반 추천 웹앱입니다.
좋아하는 향수 한 병에서 출발하거나, 취향과 조건을 조합해서 추천을 받을 수 있습니다.

- **유사 향수 찾기** — 향수 1개를 고르면 향이 가장 가까운 향수 top-5와, 왜 비슷한지(공통 accord·노트)를 보여 줍니다.
- **특징으로 찾기** — 좋아하는 향수 여러 개 + 선호 향 계열 + 지속력·확산력·낮/밤·성별·계절 조건으로 추천합니다.
- **즐겨찾기** — 마음에 든 향수를 저장해 두고 이어서 탐색합니다.

| 항목 | 내용 |
|---|---|
| 데이터 | 향수 32,545종 · accord 80종 · 노트 1,244종(위치별) |
| 방법 | 콘텐츠 기반 필터링 · 코사인 유사도 · KNN 결측 보정 · K-Means · PCA |
| 스택 | Python · Flask · pandas · scikit-learn · HTML/JS(단일 템플릿) |

## 추천 메커니즘

### 한눈에 보기

```mermaid
flowchart LR
    A[원본 데이터] --> B[향수 1개 = 벡터 1개<br>accord 80 + note 1,244]
    B --> C[결측 노트 KNN 보정]
    C --> D[가중 벡터<br>accord 0.5 + note 0.5]
    D --> E[아이템 기반<br>입력 향수 벡터]
    D --> F[프로필 기반<br>취향 평균 벡터 + 조건 필터]
    E --> G[코사인 유사도 순위]
    F --> G
    G --> H[top-N 추천]
```

### 왜 콘텐츠 기반 필터링인가

추천 시스템은 보통 "비슷한 사람들이 좋아한 것"을 쓰는 협업 필터링과, 아이템 자체의 속성을 비교하는
콘텐츠 기반 필터링으로 나뉩니다. 이 프로젝트가 가진 사용자 행동 데이터(보유·좋아요 기록)는 약 50건뿐이라
협업 필터링은 믿을 수 없다고 판단했고, 향수 자체의 속성만으로 동작하는 **콘텐츠 기반 필터링**을 택했습니다.

### 1. 향수를 벡터로 바꾸기

향수 한 병을 1,324차원 벡터로 표현합니다.

| 블록 | 차원 | 내용 |
|---|---|---|
| 향 계열(accord) | 80 | floral, woody, citrus 같은 향 계열 보유 여부 |
| 원료(note) | 1,244 | top / middle / base 위치별 원료 멀티핫 (`top__musk`, `base__musk` …) |

### 2. 비어 있는 노트 채우기 (KNN 보정)

원본 데이터는 base 노트의 약 30%, middle 노트의 약 29%가 비어 있습니다. 그대로 두면 노트가 없는 향수는
유사도가 부당하게 낮게 나옵니다.

- 먼저 외부 [Parfumo 데이터셋](https://github.com/rfordatascience/tidytuesday/blob/main/data/2024/2024-12-10/parfumo_data_clean.csv)과 매칭해 실제 노트를 회수합니다.
- 그래도 비어 있는 위치는 **KNN(k=10)** 으로 추정합니다. accord와 "채우려는 위치를 뺀 나머지 두 위치"를 기준으로
  이웃을 찾아(같은 위치끼리의 순환 참조 방지), 이웃 10개의 값을 유사도로 가중평균해 넣습니다.
- 추정으로 채운 값은 `is_estimated_*` 플래그로 실측과 구분하고, 끝까지 복구가 안 되는 41건은 제외합니다.

### 3. 유사도 계산용 가중 벡터

원본 벡터를 그대로 비교하면 두 가지 문제가 생겨서, 유사도 계산 직전에 벡터를 다시 만듭니다 ([app.py](app.py)의 `build_weighted`).

- **같은 노트는 위치가 달라도 같은 노트로 본다.** `top__musk`와 `base__musk`는 원래 서로 다른 차원이라
  "둘 다 머스크가 들어 있다"는 사실이 유사도에 잡히지 않습니다. 위치 접두사를 떼고 같은 이름끼리 묶어(최댓값)
  노트 블록을 619차원으로 합칩니다.
- **accord와 note를 동등하게 본다.** 80차원과 619차원을 그냥 이어 붙이면 차원이 많은 노트 쪽이 결과를 지배합니다.
  두 블록을 각각 L2 정규화한 뒤 가중치(accord 0.5, note 0.5)를 곱해 이어 붙입니다.

### 4. 아이템 기반 추천 — 유사 향수 찾기

입력 향수의 가중 벡터와 나머지 모든 향수 벡터의 **코사인 유사도**를 계산해, 자기 자신을 뺀 상위 N개를 추천합니다.
결과 화면에는 유사도 점수와 함께 입력 향수·추천 향수가 공유하는 accord와 노트를 나란히 보여 줘서
"왜 비슷한지"를 확인할 수 있습니다.

### 5. 프로필 기반 추천 — 특징으로 찾기

1. **하드 필터** — 지속력·확산력 범위, 낮/밤, 성별, 계절 조건에 맞는 향수만 후보로 남기고, 이미 고른 향수는 뺍니다.
2. **프로필 벡터** — 좋아하는 향수들의 벡터와, 선택한 선호 accord로 만든 벡터를 평균 내어 "취향 벡터" 하나를 만듭니다.
3. **순위** — 후보 안에서 프로필 벡터와의 코사인 유사도 순으로 정렬합니다.
4. **억지 추천 방지** — 유사도가 0.15 미만인 결과는 조건에는 맞아도 취향과 무관하다고 보고 제외합니다.

### 6. 대중성 반영 (선택)

"대중성 고려"를 켜면 최종 점수를 `유사도 × 0.85 + 대중성 × 0.15`로 계산합니다.
대중성은 평가 수(votes)를 쓰는데, 소수 유명 향수에 표가 몰리는 분포라 로그를 씌운 뒤 0~1로 정규화했습니다.

### 7. 향 카테고리와 3D 향수 지도

- **K-Means 군집화(k=5)** — accord 80차원으로 향수를 5개 카테고리로 나눕니다. k는 실루엣 스코어로 5~12를 비교해 정했습니다.
  이 카테고리는 추천 결과의 라벨과, "특징으로 찾기"의 accord 선택 화면 그룹으로 쓰입니다.

  | 카테고리(대표 accord) | 향수 수 |
  |---|---|
  | aromatic · fresh spicy · woody | 8,284 |
  | sweet · fruity · white floral | 7,506 |
  | balsamic · warm spicy · woody | 5,950 |
  | floral · citrus · white floral | 5,674 |
  | powdery · woody · floral | 5,131 |

- **PCA** — 1,324차원을 80차원으로 줄이고, 앞의 3개 축을 3D 좌표로 써서 입력 향수와 추천 향수가
  향수 공간에서 얼마나 가까운지 웹에서 시각화합니다.

![군집 시각화 (t-SNE)](perfume_clusters_tsne.png)

## 데이터셋 (비공개)

**이 저장소에는 데이터셋이 들어 있지 않습니다.** 향수 원본 데이터(`perfume.csv`, `alist3.csv`, `season.csv` 등)는
다른 분이 수집·공개한 자료를 가져와 가공한 것이라 재배포하지 않고, 코드와 문서만 공개합니다.
그래서 저장소만 받아서는 앱이 실행되지 않습니다.

데이터셋이 필요하면 **parksangwon@uos.ac.kr** 로 연락해 주세요.

## 실행 방법

데이터 CSV를 저장소 폴더에 넣은 뒤 실행합니다.

```bash
pip install flask pandas scikit-learn numpy
bash rebuild_recommendation_data.sh   # 특징 행렬 생성 (최초 1회)
python app.py
```

`http://localhost:5055`에 접속합니다.

## 데이터 파이프라인

원본 CSV가 준비되면 파생 파일은 아래 순서로 만들어집니다.

1. `build_ingredients_v2.py` — top/middle/base 노트 멀티핫 인코딩 → `ingredients_by_position.csv`, `features_full.csv`
2. `merge_parfumo_notes.py` — Parfumo 데이터셋으로 결측 노트 회수
3. `knn_impute_notes.py` — 남은 결측 노트를 KNN(k=10)으로 추정 → `features_full_imputed.csv`
4. `drop_unrecoverable.py` — 끝까지 결측인 41건 제거
5. `merge_season.py` — 계절 적합도 데이터 병합
6. `add_brand_kr.py` — 주요 브랜드 한글명 추가
7. `cluster_final.py` — accord 기반 K-Means 군집화(k=5) → `cluster_labels_final.csv`
8. `pca_80.py` — PCA 80차원 축소 → `features_pca80.csv`

## 파일 구성

| 파일 | 역할 |
|---|---|
| `app.py` | Flask 백엔드. 유사도 계산과 추천 API (`http://localhost:5055`) |
| `templates/sillage.html` | Sillage 프론트엔드 (단일 템플릿) |
| `assets/`, `docs/` | 화면 배경 이미지, README용 스크린샷 |
| `recommend_demo.py` | 아이템 기반 추천 스크립트 버전 |
| `recommend_profile.py` | 프로필 기반 추천 스크립트 버전 |
| `accord_descriptions.py`, `note_descriptions.py` | accord·노트 한 줄 설명(툴팁) |
| `rebuild_recommendation_data.sh` | 추천에 필요한 특징 행렬을 한 번에 다시 만드는 스크립트 |
| 파이프라인 스크립트 | 위 [데이터 파이프라인](#데이터-파이프라인) 참고 |
| `merge_price.py` | (선택) 외부 데이터셋에서 가격 정보 병합 |
| `cluster_pca80.py` | (비교 실험) PCA 80차원 공간에서의 군집화 — 최종은 accord 기반 `cluster_final.py` |
| `cluster_summary*.csv`, `perfume_clusters*.png` | 군집화 결과 요약과 시각화 |
| `plan.md` | 기획 배경, 설계, 실측 결과 |
| `colab.md` | Google Colab에서 실행하는 방법 |
| `SILLAGE_UI_VERIFICATION.md` | 웹 UI 구현·검증 기록 |
