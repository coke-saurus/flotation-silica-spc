# 데이터 사전 (hourly.csv)

- 대상: 구간 B (2017-03-29 12:00 ~ 2017-09-09 23:00), 3,948시간 × 32열
- 원본: Kaggle "Quality Prediction in a Mining Process" (20초 간격 737,453행)
- 유량·공기량·밀도·레벨의 단위는 원본 설명에 없어 '단위 미표기'로 둠

## 원본 열

| 열 | 의미 | 원 측정 주기 | 시간별 집계 | 품질 이슈 |
| --- | --- | --- | --- | --- |
| date | 시간대 (시 단위) | — | 인덱스 | 구간 B만 포함 |
| % Silica Concentrate | 정광 실리카 함량(%), CTQ | 1시간(실험실) | 첫 값 | 복사 366h, 보간 309h |
| % Iron Concentrate | 정광 철 함량(%) | 1시간(실험실) | 첫 값 | Silica와 같은 시기 중단(403h 겹침) |
| % Silica Feed | 원료 실리카 함량(%) | 6~9시간 | 첫 값 | 25h 이상 고정 1,560h |
| % Iron Feed | 원료 철 함량(%) | 6~9시간 | 첫 값 | Silica Feed와 같은 시점에 바뀜, 25h 이상 고정 1,560h |
| Starch Flow | 전분(철광물 억제제) 유량, 단위 미표기 | 20초 | 평균 | 순간 0 280행, 18행 이상 0인 시간 1h(8/2 19시) |
| Amina Flow | 아민(실리카 포수제) 유량, 단위 미표기 | 20초 | 평균 | 242~740, 0 없음 |
| Ore Pulp Flow | 광석 펄프 유량, 단위 미표기 | 20초 | 평균 | 376~418로 좁음, 정지 흔적 없음 |
| Ore Pulp pH | 펄프 pH | 20초 | 평균 | 8.75~10.81 |
| Ore Pulp Density | 펄프 밀도, 단위 미표기 | 20초 | 평균 | 1.52~1.85 |
| Flotation Column 01·02·03·06·07 Air Flow | 각 부유선별 컬럼 공기량, 단위 미표기 | 20초 | 평균 | 한 시간 내내 고정 0.3% |
| Flotation Column 04 Air Flow | 4번 컬럼 공기량, 단위 미표기 | 20초 | 평균 | 4/11 11시까지 고착, 이후 286~310 좁은 범위 |
| Flotation Column 05 Air Flow | 5번 컬럼 공기량, 단위 미표기 | 20초 | 평균 | 4/11 11시까지 고착, 이후 286~310 좁은 범위 |
| Flotation Column 01~07 Level | 각 컬럼 액위, 단위 미표기 | 20초 | 평균 | 한 시간 내내 고정 0.1~0.2% |

## 품질 표시 열 (감사 결과)

| 열 | 정의 | 근거 | True 또는 합계 |
| --- | --- | --- | --- |
| rows_in_hour | 원 데이터의 시간당 행 수 | Q1 | 180이 아닌 시간은 4/10 00시(179) 하나 |
| starch_zero_rows | 시간 내 Starch Flow < 1인 행 수 | Q5 | 합계 280행 |
| starch_off | starch_zero_rows ≥ 18 (시간의 10% 이상) | Q5 | 1h (8/2 19시) |
| lab_interpolated | 시간 내 Silica 고유값 > 1 (보간), Silica 기준 판정 | Q3·Q4 | 309h |
| lab_copied | Silica 같은 값 3h 이상 연속 구간의 둘째 시간부터 | Q4 | 366h |
| feed_frozen | Silica Feed 같은 값 25h 이상 연속 구간 전체 | Q3·Q4 | 1,560h |
| sensor_stuck | 2017-04-11 12:00 이전 (Air Flow 04·05 고착) | Q3·Q4 | 312h |
| lab_valid | lab_copied도 lab_interpolated도 아님 = 관리도에 쓸 실측 | Q4 | 3,273h (82.9%) |
