# OSS개발 과제 - 스트리밍 알고리즘 2종 구현

## 선택한 알고리즘
- Bloom Filter: 사용자-영화 쌍의 포함 여부 근사 판정
- Count-Min Sketch: 영화별 평점 횟수 근사 추정

## 데이터셋
- MovieLens 1M
- 파일: `ratings.dat`
- 레코드 수: 1,000,000개 이상
- 다운로드 주소: https://files.grouplens.org/datasets/movielens/ml-1m.zip

## 실행 방법

```bash
python main.py
```

인터넷 연결이 되면 코드가 자동으로 데이터셋을 다운로드합니다.
만약 다운로드가 안 되면 위 주소에서 `ml-1m.zip`을 직접 받은 뒤 압축을 풀어서 아래 경로가 되게 넣으면 됩니다.

```text
data/ml-1m/ratings.dat
```

## 실행 후 생성되는 파일

```text
results/bloom_results.csv
results/cms_results.csv
results/summary.txt
results/report_results.md
results/bloom_fpr.png
results/cms_mae.png
results/memory_compare.png
results/time_compare.png
```

## 제출 보고서 작성 방법

1. `results/report_results.md` 내용을 Word 또는 한글에 붙여넣습니다.
2. 그래프 이미지 4개를 보고서에 추가합니다.
3. 본인 GitHub 주소를 보고서 앞부분 또는 마지막에 추가합니다.
4. PDF로 저장해서 제출합니다.

## Git 커밋 예시

```bash
git add main.py README.md
git commit -m "Implement streaming algorithms"

git add results report_results.md
git commit -m "Add experiment results and analysis"
```
