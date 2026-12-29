# Galaxy S20 FE 세로 화면용 시간표 웹 캡처 제작 명세

## 1. 작업 목적

이 문서는 Codex에게 전달하기 위한 구현 기준 문서입니다.

목표는 **Galaxy S20 FE 화면에 꽉 차는 세로형 시간표 웹 화면**을 HTML/CSS로 만든 뒤, 그 화면을 캡처해서 **사진/이미지처럼 사용**하는 것입니다.

즉, 최종 목적은 반응형 웹사이트 배포가 아니라:

1. HTML로 시간표 화면 제작
2. Galaxy S20 FE 세로 화면 기준으로 꽉 차게 표시
3. 해당 화면을 캡처
4. 캡처 이미지를 사진 파일처럼 사용

입니다.

---

## 2. 대상 기기

- 제품명: **Galaxy S20 FE**
- 사용자가 언급한 모델명: `SM-G870G/DS`
- 확인 필요 사항: Galaxy S20 FE 계열에서 일반적으로 확인되는 모델명은 `SM-G780G/DS`, `SM-G781` 계열입니다. `SM-G870G/DS`는 오타일 가능성이 있으므로, 구현 기준은 **Galaxy S20 FE 화면 기준**으로 잡습니다.

---

## 3. 핵심 해상도 기준

### 3-1. 웹 화면 제작 기준

시간표 HTML/CSS를 만들 때 기준으로 잡아야 하는 크기는 실제 물리 해상도인 `1080 × 2400`이 아니라, 브라우저와 CSS에서 사용하는 **CSS viewport 해상도**입니다.

세로 화면 기준 권장 크기:

```text
412 × 914 px
```

즉, CSS 기준으로는 다음처럼 생각하면 됩니다.

```text
가로: 412px
세로: 914px
```

---

### 3-2. 실제 기기 물리 해상도

Galaxy S20 FE의 실제 디스플레이 해상도는 다음과 같습니다.

```text
1080 × 2400 px
```

하지만 HTML/CSS 배치 기준으로는 이 값을 직접 사용하지 않는 것이 좋습니다.

---

### 3-3. DPR / devicePixelRatio

Galaxy S20 FE의 viewport 기준 DPR은 약 다음과 같습니다.

```text
DPR: 2.625
```

관계는 대략 다음과 같습니다.

```text
412 CSS px × 2.625 ≒ 1080 physical px
914 CSS px × 2.625 ≒ 2400 physical px
```

따라서 웹 레이아웃은 **412 × 914 CSS px** 기준으로 만들고, 더 선명한 이미지가 필요하면 캡처나 export 단계에서 배율을 올리는 방식이 좋습니다.

---

## 4. 최종 구현 방향

### 반드시 세로 화면만 고려

이번 작업에서는 가로모드는 고려하지 않습니다.

기준 화면:

```text
portrait only
412 × 914 CSS px
```

### 권장 레이아웃 방식

HTML 안에 전체 화면을 감싸는 루트 컨테이너를 하나 만들고, 이 컨테이너를 정확히 `412px × 914px`로 고정합니다.

예시 구조:

```html
<body>
  <main class="capture-root">
    <!-- 시간표 내용 -->
  </main>
</body>
```

권장 CSS:

```css
* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

body {
  display: flex;
  justify-content: center;
  align-items: center;
  background: #000;
}

.capture-root {
  width: 412px;
  height: 914px;
  overflow: hidden;
  background: #fff;
}
```

---

## 5. viewport meta 태그

모바일 화면 기준으로 정확하게 보려면 `head`에 아래 meta 태그를 넣습니다.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
```

다만 이번 작업의 핵심은 실제 모바일 브라우저 주소창까지 포함한 일반 웹 사용성이 아니라, **캡처용 정적 화면**입니다. 따라서 최종 캡처 기준은 `capture-root`의 `412 × 914px` 크기를 우선합니다.

---

## 6. 시간표 제작 시 주의사항

### 6-1. 1080 × 2400 기준으로 CSS를 만들지 말 것

`1080 × 2400`은 실제 물리 픽셀 해상도입니다.

CSS에서 아래처럼 직접 잡는 것은 권장하지 않습니다.

```css
/* 비추천 */
.capture-root {
  width: 1080px;
  height: 2400px;
}
```

이렇게 만들면 실제 모바일 CSS viewport 기준보다 너무 큰 화면이 되어, 브라우저에서 축소되거나 캡처 시 의도와 다르게 보일 수 있습니다.

---

### 6-2. CSS 기준은 412 × 914로 잡을 것

권장:

```css
.capture-root {
  width: 412px;
  height: 914px;
}
```

---

### 6-3. 시간표는 한 화면 안에 들어오게 구성

화면 캡처용이므로 세로 스크롤 없이 한 장에 들어오는 것이 좋습니다.

권장 조건:

- `body` 스크롤 없음
- `.capture-root` 내부 스크롤 없음
- 시간표 전체가 `412 × 914px` 안에 들어와야 함
- 텍스트가 너무 작아지지 않도록 행/열 수를 조정
- 과목명이 길면 줄바꿈 또는 축약 표시 사용

---

## 7. 캡처 기준

### 7-1. 개발 중 미리보기 기준

Chrome DevTools에서 모바일 기기 크기를 직접 지정할 경우:

```text
Width: 412
Height: 914
Device Pixel Ratio: 2.625
Orientation: Portrait
```

또는 단순 레이아웃 확인만 할 경우:

```text
Width: 412
Height: 914
```

만 맞춰도 됩니다.

---

### 7-2. 최종 이미지 품질

선명한 이미지를 얻고 싶다면 두 가지 방식 중 하나를 선택합니다.

#### 방식 A: CSS viewport 그대로 캡처

```text
이미지 크기: 412 × 914 px
```

장점:

- CSS 기준과 완전히 동일
- 구현과 확인이 쉬움

단점:

- 확대하면 이미지가 작거나 흐릴 수 있음

#### 방식 B: DPR 반영해서 고해상도 캡처

```text
이미지 크기: 약 1080 × 2400 px
```

장점:

- 실제 Galaxy S20 FE 해상도에 가까운 이미지
- 확대하거나 공유할 때 더 선명함

단점:

- 캡처 도구 설정이 필요할 수 있음

이번 목적이 “사진 이미지처럼 사용”이라면, 가능하면 **방식 B**가 더 좋습니다.
단, HTML/CSS 레이아웃 자체는 계속 **412 × 914 CSS px** 기준으로 유지해야 합니다.

---

## 8. Codex에게 요청할 구현 요약

Codex에게는 아래 기준으로 작업을 요청하면 됩니다.

```text
Galaxy S20 FE 세로 화면 캡처용 시간표 HTML을 만들어줘.
웹 화면은 실제 모바일 CSS viewport 기준으로 412 × 914px에 꽉 차게 구성해줘.
가로모드는 고려하지 않고 세로 화면만 지원하면 돼.
최종 목적은 웹페이지 사용이 아니라, 이 화면을 캡처해서 이미지로 쓰는 것이야.
따라서 body와 capture-root에 스크롤이 생기지 않게 하고, 시간표 전체가 한 화면 안에 들어오게 해줘.
CSS 기준 크기는 412 × 914px로 잡고, 실제 기기 물리 해상도 1080 × 2400은 캡처/export 단계에서만 참고해줘.
```

---

## 9. 추천 결론

최종 기준은 다음과 같습니다.

```text
제작 기준: 412 × 914 CSS px
방향: 세로 전용
실제 기기 해상도 참고값: 1080 × 2400 physical px
DPR 참고값: 2.625
최종 용도: HTML 화면 제작 후 캡처해서 이미지로 사용
```

가장 중요한 점은 다음 한 줄입니다.

```text
HTML/CSS는 412 × 914로 만들고, 선명한 최종 이미지는 1080 × 2400에 가깝게 캡처한다.
```

---

## 10. 참고 출처

- Samsung 공식/지원 문서 기준: Galaxy S20 FE 계열 Main Display Resolution은 `1080 × 2400 (FHD+)`로 확인됨.
- YesViz 등 viewport 데이터 기준: Samsung Galaxy S20 FE CSS viewport는 `412 × 914`, DPR은 약 `2.625`로 정리되어 있음.

