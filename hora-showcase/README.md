# HORA — Web Showcase (웹쇼잉) · v2

KOCOM × HORA 스마트 월패드 브랜드 쇼잉.

## 디자인 원칙 (중요)
- **그라디언트 절대 금지.** 모든 배경은 솔리드(플랫) 컬러.
- **섹션 = 하나의 키컬러 블록**, 인접 섹션은 명암 반전 (Shelby 레퍼런스 방식).
- **섹션당 텍스트 최소화** — 한 문장 + 하나의 인터랙션에 집중 (fromanother 레퍼런스).
- 키컬러 4색만: 오렌지 `#FD7726` · 민트 `#00E5CC` · 크림 `#FAF6F0` · 잉크 `#0A0908`.
- 타이포: 영문/숫자 = **Boldonse**, 한글 = **Pretendard**(헤비). `font-synthesis:none`으로 Boldonse 인조볼드 방지.

## 여는 법
`index.html` 더블클릭. 빌드 불필요. (데스크톱 Chrome/Safari 권장)

## 폴더
```
hora-showcase/
├─ index.html      ← 쇼잉 본체 (단일 HTML, CSS·JS 인라인)
├─ assets/         ← 렌더 이미지 + Boldonse 폰트 + 로고/아이콘
└─ README.md
../hora-wallpad/index.html  ← 라이브 월패드 (iframe 임베드, 상대 위치 유지 필수)
```

## 섹션 (컬러 블록 순서)
1. **Hero** — INK · 거대 HORA + 플랫 오렌지 해 + 라이브 시계
2. **Statement** — CREAM · "거주의 무드…비어 있었다" + 거대 오렌지 `800만`
3. **Time** — 플랫 컬러 모핑 · 시간대 스크러버(아침→밤, 색·인사 전환)
4. **Values** — ORANGE · Timeless Flow / Warm Technology / Universal Care (호버 확장)
5. **Stories** — INK · 페르소나 3인 핀 가로스크롤(사진+인용만)
6. **Wallpad** — CREAM · 라이브 월패드 iframe + 인터랙션 칩
7. **Compare** — INK · 아침/밤 Before-After 슬라이더
8. **System** — CREAM · 컬러(클릭 복사)·타입·아이콘
9. **Closing** — INK + 민트 · "좋은 밤 되세요, 예진님"

## 개발 메모
- 우측 **타임레일**: 스크롤 진행도 → 06:00~23:30, 밤엔 민트로.
- `?nofx=1` : 로더/스무스스크롤 끔(스크린샷·디버그). 그라디언트 검증: `grep -i gradient index.html` → 코멘트 외 0건.
- GSAP/Lenis CDN 실패 시에도 콘텐츠 정적 노출. `prefers-reduced-motion` 대응.
