<p align="center">
  <img src="assets/repo-logo.svg" alt="workspace logo" width="100%">
</p>

# workspace

임근식(Geunsik Lim)의 GitHub Pages **작업 공간** 랜딩 페이지입니다.

- **Live site:** https://leemgs.github.io/workspace/

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | Pretendard 폰트 · 라이트/다크 모드 · 반응형 대표 프로젝트 랜딩 페이지 |
| `_config.yml` | GitHub Pages(Jekyll) 메타데이터 |

## 연결된 프로젝트

- **전체 프로젝트 허브:** https://leemgs.github.io/github-projects/
- **버킷리스트:** https://leemgs.github.io/bucket-list/
- **생애설계 자문 포털:** https://leemgs.github.io/life-plan/
- **My Memo:** https://leemgs.github.io/mymemo/
- **주말농장 아지트:** https://leemgs.github.io/weekend-farm/
- **Geunsik's Photorama:** https://leemgs.github.io/photorama/

새 공개 프로젝트가 추가되면 [github-projects](https://github.com/leemgs/github-projects)의 `docs/projects.json`과 이 페이지의 대표 프로젝트 카드를 함께 갱신합니다.

## 로컬 미리보기

별도 JavaScript 빌드 없이 정적 HTML을 미리 볼 수 있습니다.

```sh
python3 -m http.server 8000
```

`http://localhost:8000/`을 열어 페이지를 확인하세요. Pretendard 웹폰트와 연결된 프로젝트는 네트워크가 필요합니다. GitHub Pages의 Jekyll 메타데이터는 `_config.yml`에서 관리합니다.
