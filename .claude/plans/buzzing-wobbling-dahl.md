# Hero 섹션 프로필 사진 추가

## Context
이전에 완성한 다크모드 리뉴얼 `index.html`의 Hero 섹션이 텍스트 중앙 정렬 단일 컬럼 구조다.
레퍼런스(`화면 캡처 2026-03-08 012239.png`)처럼 좌: 텍스트 / 우: 프로필 사진의 2컬럼 레이아웃으로 변경 요청.
- 프로필 사진 없음 → 원형 placeholder로 자리 표시
- 프레임 스타일: 원형 + indigo/violet 글로우 링

## 수정 파일
- `D:\Study\Claude Code\my-profile-site\index.html` (Hero 섹션만 수정)

---

## 변경 내용

### Hero 섹션 레이아웃 변경
- **기존**: `text-center` 단일 컬럼, 텍스트 + 버튼 중앙 정렬
- **변경**: `grid md:grid-cols-2` 2컬럼 (좌: 텍스트, 우: 사진)
  - 모바일(< md): 텍스트 상단, 사진 하단으로 스택
  - 텍스트 컬럼: 좌측 정렬 (`text-left`)

### 오른쪽 사진 영역 구조
```
<div> (flex center)
  <div class="photo-wrapper"> (상대 위치 컨테이너)
    <!-- 회전하는 그라디언트 링 -->
    <div class="glow-ring"></div>
    <!-- 원형 사진 영역 -->
    <div class="photo-circle"> (w-64 h-64 원형, bg-slate-700)
      <!-- 사람 실루엣 SVG 아이콘 (placeholder) -->
      <svg> ... </svg>
      <!-- 실제 사진으로 교체 시: <img src="photo.jpg" class="rounded-full"> -->
    </div>
  </div>
</div>
```

### CSS 추가 (`.photo-wrapper`, `.glow-ring`, `.photo-circle`)
```css
.photo-wrapper {
  position: relative;
  width: 280px; height: 280px;
}

.glow-ring {
  position: absolute;
  inset: -8px;
  border-radius: 50%;
  background: conic-gradient(from 0deg, #818cf8, #a78bfa, #818cf8);
  animation: spin-ring 6s linear infinite;
  filter: blur(4px);
  opacity: 0.8;
}

@keyframes spin-ring {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.photo-circle {
  position: absolute;
  inset: 8px;
  border-radius: 50%;
  background: #1e1b2e;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  box-shadow: 0 0 60px rgba(129,140,248,0.4), inset 0 0 30px rgba(0,0,0,0.5);
}
```

### Hero 내부 텍스트 정렬 조정
- h1, typing 텍스트, 설명 문단: `text-left` (md 이상)
- 버튼 row: `justify-start` (md 이상)
- 스크롤 다운 인디케이터: `absolute bottom-8 left-1/2` 유지

---

## 검증 방법
1. 브라우저에서 `index.html` 열어 Hero 섹션 좌우 2컬럼 확인
2. DevTools 375px → 모바일에서 텍스트 위/사진 아래 스택 확인
3. 글로우 링 회전 애니메이션 동작 확인
4. (선택) 실제 프로필 사진으로 교체 시 `photo-circle` 내부 `<img>` 태그로 변경
