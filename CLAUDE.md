# Portfolio 편집 지침

> 이 파일은 Claude Code가 포트폴리오를 수정할 때 참고하는 규칙입니다.
> 다른 컴퓨터에서 `claude`를 실행하면 자동으로 읽힙니다.

## 프로젝트 개요
- 장민준(ggoljunsa) 개인 포트폴리오 웹사이트
- 단일 HTML 파일 3개 (한국어/영어/일본어) + 이미지 폴더
- GitHub Pages로 호스팅

## 파일 구조
```
portfolio/
  index.html       # 한국어 (KO) — 기본
  en.html           # 영어 (EN)
  ja.html           # 일본어 (JA)
  images/           # 프로젝트 배너·스크린샷 (로컬 파일)
  CLAUDE.md         # 이 파일 (편집 지침)
  README.md         # GitHub용 설명
```

## 편집 규칙

### 프로젝트 추가
1. **3개 파일 모두** 동일한 위치에 카드를 추가해야 함 (index.html, en.html, ja.html)
2. 카드 구조:
```html
<div class="proj-card">
  <img class="proj-img" src="images/배너파일.png" alt="프로젝트명">
  <div class="proj-header">
    <h3>프로젝트명</h3>
    <div class="proj-sub">설명 · 기간 · 팀 구성</div>
  </div>
  <div class="proj-meta">
    <span class="tag engine">엔진명</span>
    <span class="tag award">수상 내역</span>
  </div>
  <div class="proj-body">프로젝트 설명</div>
  <div class="proj-links">
    <a class="proj-link" href="URL" target="_blank">라벨</a>
  </div>
</div>
```
3. 배너 이미지는 `images/` 폴더에 추가
4. 태그 클래스: `.tag`(기본), `.tag.engine`(엔진/노란색), `.tag.award`(수상/핑크)

### 프로젝트 수정
- 설명 텍스트만 수정: 해당 `.proj-body` 내용 변경 (3개 파일 각각)
- 이미지 교체: `images/` 파일 교체 후 `src` 경로 확인
- 링크 추가: `.proj-links` 안에 `<a class="proj-link">` 추가

### 섹션 순서
1. Hero (이름, 태그라인, 통계)
2. About (학력, 어학, 활동, 지원)
3. Research (UGRP)
4. Awards & Dev Log (타임라인)
5. Games (10)
6. Programming (4)
7. Design (13)
8. Startup & Activities
9. Skills
10. Contact

### CSS 태그 종류
| 클래스 | 용도 | 색상 |
|--------|------|------|
| `.tag` | 기본 기술 태그 | 파란색 |
| `.tag.engine` | 게임 엔진 | 노란색 |
| `.tag.award` | 수상/선정 | 핑크 |

### 언어 스위처
- Nav의 `.lang` 안에 KO/EN/JA 링크
- 현재 언어의 `<a>`에 `class="active"` 부여
- index.html → KO active, en.html → EN active, ja.html → JA active

## 배포
```bash
git add -A && git commit -m "update" && git push
```
GitHub Pages는 main 브랜치 루트에서 자동 배포됩니다.

## 하지 말 것
- CSS를 별도 파일로 분리하지 않음 (단일 HTML 유지)
- 외부 CDN/라이브러리 추가하지 않음 (순수 HTML+CSS)
- 이미지를 외부 URL로 참조하지 않음 (로컬 파일만)
- 한 언어만 수정하고 나머지를 빼먹지 않음
