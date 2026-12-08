---
version: alpha
name: 중랑정책미디어 (jungnang-media)
description: 중랑정책미디어 진열 사이트 jungnang-media.vercel.app의 디자인 기준. style.css의 실제 값에서 뽑았다(2026-12-08). 쌍둥이 매체 중랑브리핑과 앞으로 생길 정책 미디어도 이 틀을 기본으로 쓴다.
colors:
  paper: "#f6f3ec"
  card: "#fffdf8"
  ink: "#1d2433"
  navy: "#18264a"
  red: "#c43f26"
  muted: "#636b7d"
  line: "#d9d3c5"
  green: "#2f7d5b"
  gold: "#e5b13a"
  gray-blue: "#7d869b"
  tag-overseas-bg: "#e2e8f7"
  tag-overseas-text: "#1f3a8a"
  tag-research-bg: "#e6f2ea"
  tag-research-text: "#1f6145"
  tag-government-bg: "#f6ecd5"
  tag-government-text: "#7a5a0c"
  tag-press-bg: "#eeeeee"
  tag-press-text: "#555555"
  tag-local-bg: "#fde3dc"
  tag-local-text: "#a3311b"
typography:
  masthead:
    fontFamily: Noto Sans KR
    fontSize: 92px
    fontWeight: 900
    lineHeight: 1.05
    letterSpacing: -2px
  motto:
    fontFamily: Noto Serif KR
    fontSize: 18px
    fontWeight: 700
  headline-lead:
    fontFamily: Noto Serif KR
    fontSize: 46px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -1px
  section-title:
    fontFamily: Noto Serif KR
    fontSize: 26px
    fontWeight: 700
  card-title:
    fontFamily: Noto Serif KR
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.4
  question:
    fontFamily: Noto Serif KR
    fontSize: 22px
    lineHeight: 1.45
  body:
    fontFamily: Noto Sans KR
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
  eyebrow:
    fontFamily: Noto Sans KR
    fontSize: 12px
    fontWeight: 700
    letterSpacing: 2px
rounded:
  xs: 2px
  sm: 4px
  md: 6px
  lg: 10px
  pill: 999px
spacing:
  xs: 4px
  sm: 6px
  md: 14px
  lg: 22px
  gutter: 24px
  container: 1180px
components:
  masthead-rule:
    backgroundColor: "{colors.navy}"
    height: 4px
  card:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
  question-panel:
    backgroundColor: "{colors.navy}"
    textColor: "#FFFFFF"
    typography: "{typography.question}"
    rounded: "{rounded.xs}"
    padding: 22px
  button:
    backgroundColor: "#FFFFFF"
    textColor: "{colors.navy}"
    rounded: "{rounded.sm}"
    padding: 4px 12px
  button-hover:
    backgroundColor: "{colors.navy}"
    textColor: "#FFFFFF"
  tag:
    backgroundColor: "#ebe6da"
    textColor: "{colors.navy}"
    rounded: "{rounded.pill}"
    padding: 1px 8px
  nav-active:
    textColor: "{colors.red}"
  footer-rule:
    backgroundColor: "{colors.navy}"
    height: 4px
---

## Overview

신문처럼 읽히고, 오늘 판이 먼저 보인다. 모토는 "밖에서의 촉이, 중랑을 건강하게 하는 침으로."다. 종이색 바탕에 네이비 잉크, 빨강 포인트 하나로 짠 조용한 지면이다. 독자는 구청 직원·간부이고, 3분 안에 읽고 질문 하나를 가져가게 하는 것이 화면의 목적이다.

상세 규칙(신문의 문법, 피드와 폴백, 배포·검수)은 Claude 스킬 media-site-desk가 정한다. 이 파일은 그 스킬이 가리키는 값의 기준표다. style.css의 :root 값이나 컴포넌트를 바꾸면 이 파일도 같은 커밋에서 고친다.

## Colors

- **paper · card:** 종이 바탕과 카드 면. 카드가 바탕보다 조금 밝다.
- **ink · muted · line:** 본문 글자, 보조 글자(날짜·설명), 괘선.
- **navy:** 제호, 제목, 질문 상자, 제호 아래 굵은 선. 매체의 얼굴색.
- **red:** 하나뿐인 포인트. 지면명(시리즈), 켜진 메뉴, 영문 머리글, 제호의 강조 글자. 넓은 면을 칠하지 않는다.
- **green · gold · gray-blue:** 도식(흐름, 엮음표 칸, 게이지)과 메모 상자 테두리에만 쓴다.
- **출처 꼬리표 색:** 해외(파랑)·국내연구(초록)·정부(황토)·언론(회색)·중랑(연한 빨강). 외부 8 : 중랑 2 비율이 한눈에 보이게 하는 장치라 색을 바꾸지 않는다.

## Typography

- 제호는 Noto Sans KR 900, 제목·질문·모토는 Noto Serif KR, 본문은 Noto Sans KR. 글꼴을 새로 들이지 않는다.
- 제호와 머리기사 크기는 `clamp()`로 화면에 맞춘다. 표의 값은 큰 화면 상한이다(제호 40~92px, 600px 이하 30~40px, 머리기사 28~46px).
- 질문은 늘 세리프·네이비로, 카드 안에서 눈에 띄게.
- 영문 머리글(eyebrow)은 12px 굵게, 자간 2px, 대문자.

## Layout

- 본문 폭 1180px, 좌우 여백 24px.
- 첫 화면 순서: 윗줄(날짜) → 제호 → 모토 줄과 네이비 4px 선 → 메뉴 → 오늘 판(크게) → 다른 지면(작게).
- 900px 이하에서 앞면 두 단이 한 단으로, 방 안내가 두 단으로 바뀐다. 600px 이하에서 제호를 줄이고 부제를 아래로 내린다.
- 확인 폭: 390·768·1180·1440px.

## Elevation & Depth

그림자를 쓰지 않는다. 높이는 괘선(line 1px)과 면의 밝기 차이(paper와 card), 네이비 굵은 선(제호 아래·하단 4px)으로 나눈다. 종이 신문처럼 평평하다.

## Shapes

- 모서리는 작다. 카드·버튼·상자 4px, 질문 상자와 작은 썸네일 2px, 검색창 6px.
- 꼬리표와 필터 칩만 알약(999px).
- 지면 이미지는 크게, 모서리를 거의 깎지 않는다(3px).

## Components

- **제호 줄(masthead-rule):** 제호 아래 네이비 4px 선이 '오늘 판'의 시작이다.
- **card:** 카드 면, 괘선 1px, 4px 모서리. 지면명(빨강) → 제목(세리프 네이비) → 요지 두 줄 → 점선 위 질문 하나 → 원문 링크.
- **question-panel(.qpanel):** 네이비 바탕 흰 글자, 세리프 22px. 그 호의 질문 하나.
- **button(.btn):** 흰 바탕, 네이비 테두리·글자. 호버하면 반전.
- **tag:** 알약 꼬리표. 출처별 색은 Colors 절의 꼬리표 토큰을 쓴다.
- **nav-active:** 켜진 메뉴는 빨강 글자와 빨강 밑줄 2px.
- **chimbox:** 연한 빨강 바탕의 '중랑에 적용한다면' 상자. 침은 편집국 의견임을 드러낸다.
- **footer:** 위쪽 네이비 4px 선, 발행처·발행인·편집헌장·정정 링크.

## Do's and Don'ts

- Do: 모든 지면 카드에 지면명·호수(제N호 · Vol.N)·발행일을 붙인다.
- Do: 지면 이미지는 크게, 사진 위에 글자를 얹지 않는다. 캡션에 출처를 쓴다.
- Do: 정정 기록 링크를 하단에 늘 둔다.
- Do: `prefers-reduced-motion`이면 움직임을 모두 멈춘다.
- Don't: 포털식 배너, 자동 슬라이드, 팝업, 그림자.
- Don't: 빨강으로 넓은 면 칠하기, 출처 꼬리표 색 바꾸기.
- Don't: POLL SIGNAL을 이 사이트에 올리기, 자리 채움용 가짜 숫자·인용·사진 남기기.
