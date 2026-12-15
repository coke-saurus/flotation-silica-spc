# 부유선별 공정 불순물(% Silica) 품질관리 분석 — DMAIC

> 한 줄 요약: (분석이 끝난 뒤 결론과 숫자 1개로 작성)

## 1. 데이터 고지
- 출처: Kaggle "Quality Prediction in a Mining Process" (edumagalhaes)
- 원본 CSV는 용량 때문에 저장소에 포함하지 않음. 위 페이지에서 받아 `data/raw/`에 넣으면 재현 가능
- 보조 모듈의 모의(simulated) 데이터는 `sim/` 폴더에 따로 두고 별도로 표기함

## 2. 문제 정의
(CTQ, USL 가정과 근거)

## 3. 분석 흐름
(Define → Measure → Analyze → Improve → Control 도식)

## 4. 핵심 결과
(대표 관리도, 이상 이벤트 표, 원인 후보 표)

## 5. 개선안과 관리계획서

## 6. 보조 모듈: 모의 성적서와 OOS 흐름

## 7. 한계와 현업이라면 추가로 할 검증

## 8. 재현 방법
1. `data/raw/`에 원본 CSV 배치
2. `notebooks/` 안의 노트북을 번호 순서대로 실행

## 9. 폴더 구조
```
data/raw/         원본 데이터 (수정 금지, 저장소 제외)
data/processed/   가공 데이터
notebooks/        분석 노트북 (01_, 02_ … 순서)
docs/             프로젝트 차터, 데이터 사전, 작업 메모
```
