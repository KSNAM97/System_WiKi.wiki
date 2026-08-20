# HTML 기초 (HyperText Markup Language)

> HTML 기본 구조, 블록·인라인 요소, 태그 종류, 폼, 시맨틱 요소

## HTML이란?

- **H**yper**T**ext **M**arkup **L**anguage
- 웹 페이지의 구조를 만드는 마크업 언어
- 브라우저가 HTML 코드를 파싱(해석)하여 화면에 표시

```
HTML 코드 → 브라우저 파싱 → 웹페이지 렌더링
```

### HyperText / Markup / Language

**HyperText**
- 하이퍼링크를 통해 문서와 문서를 연결하는 기능
- 웹사이트에서 특정 단어를 클릭하면 다른 페이지로 이동하는 것이 HyperText의 특징
- `<a>` 태그를 사용하여 구현

**Markup**
- 텍스트에 구조를 부여하거나 표시하기 위해 사용
- HTML에서는 특정 태그로 감싸서 구조를 정의
- 예: `<p>`는 문단, `<h1>`은 제목

**Language**
- 사람이 작성한 코드를 웹 브라우저가 해석하고 표현하는 언어
- HTML만의 문법과 규칙이 존재함

### 개발자 도구

웹 브라우저에는 개발자 도구가 탑재되어 있다.

- HTML, CSS 코드 확인
- 모바일 화면 모니터링
- 네트워크 상태 점검
- 스크립트 명령어 확인 등

단축키: `F12` 또는 `Ctrl+Shift+I`

### 코드 에디터 (텍스트 편집기)

HTML 파일을 만들거나 수정하려면 텍스트 편집기를 사용한다.
코드 에디터는 자동완성, 하이라이팅 등 편의 기능이 추가된 고급 메모장이다.

| 에디터 | 특징 |
|--------|------|
| Brackets | 초보자에게 적합, 간단한 인터페이스 |
| Visual Studio Code (VSCode) | 다양한 플러그인, 높은 확장성 |
| Notepad++ | 가볍고 빠른 실행 속도 |

결과 확인은 웹 브라우저(크롬, 파이어폭스, 엣지, 사파리 등)를 사용한다.

---

## 기본 구조

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>페이지 제목</title>
</head>
<body>
    <!-- 화면에 표시되는 내용 -->
    <h1>안녕하세요</h1>
    <p>HTML 기초입니다.</p>
</body>
</html>
```

### 구조 설명

| 태그/요소 | 역할 |
|---------|------|
| `<!DOCTYPE html>` | HTML5 표준 선언 |
| `<html lang="ko">` | HTML 문서 시작, 언어 지정 |
| `<head>` | 브라우저에는 보이지 않는 메타 정보 |
| `<meta charset="UTF-8">` | 문자 인코딩 (한글 깨짐 방지) |
| `<title>` | 브라우저 탭에 표시되는 제목 |
| `<body>` | 실제 화면에 표시되는 내용 |
| `<!-- 주석 -->` | 코드 설명, 화면에 표시 안 됨 |

---

## 태그 형식

### 쌍 태그 (Paired Tag)

```html
<tagname>내용</tagname>

<!-- 예시 -->
<h1>제목</h1>
<p>문단</p>
<strong>굵게</strong>
```

### 단일 태그 / 빈 태그 (Void Tag)

```html
<tagname/>   또는   <tagname>

<!-- 예시 -->
<br>         <!-- 줄바꿈 -->
<hr>         <!-- 수평선 -->
<img src="...">   <!-- 이미지 -->
<input type="text">  <!-- 입력창 -->
<meta charset="UTF-8">  <!-- 메타 정보 -->
```

### 속성 (Attribute)

```html
<tagname 속성명="속성값">내용</tagname>

<!-- 예시 -->
<img src="./images/photo.jpg" alt="사진 설명" width="300">
<a href="https://www.naver.com" target="_blank">네이버</a>
```

---

## 텍스트 관련 태그

### 제목 태그 h1~h6

```html
<h1>h1 - 가장 큰 제목</h1>
<h2>h2</h2>
<h3>h3</h3>
<h4>h4</h4>
<h5>h5</h5>
<h6>h6 - 가장 작은 제목</h6>
```

### 문단 / 줄바꿈

```html
<!-- 문단 (위아래에 여백 생성) -->
<p>첫 번째 문단입니다.</p>
<p>두 번째 문단입니다.</p>

<!-- 줄바꿈 (여백 없이 줄만 바꿈) -->
줄1<br>
줄2<br>
줄3

<!-- 공백 여러 개 -->
여기는&nbsp;&nbsp;&nbsp;공백이 3개
```

> HTML에서 Enter 키를 눌러도 실제 화면에서 줄바꿈이 되지 않는다.
> 줄바꿈을 위해서는 `<br>` 태그를 사용해야 하며,
> 공백을 여러 개 표시하려면 `&nbsp;`를 사용한다.

### 인라인 텍스트 태그

```html
<b>굵게 (표현용)</b>
<strong>굵게 (강조 의미, 스크린리더가 강조 발음)</strong>

<i>기울임 (표현용)</i>
<em>기울임 (강조 의미)</em>

<u>밑줄</u>

<s>취소선</s>
<del>취소선 (삭제 의미)</del>

<big>큰 글씨</big>
<small>작은 글씨</small>

<mark>형광펜</mark>

100<sup>2</sup>   <!-- 위 첨자: 100² -->
H<sub>2</sub>O   <!-- 아래 첨자: H₂O -->

<hr>   <!-- 수평선 구분선 -->
```

---

## 블록 vs 인라인 요소

### 블록 레벨 요소 (Block Element)

- 한 줄 전체를 차지
- 다음 요소가 자동으로 다음 줄에 배치
- width, height, margin, padding 자유롭게 설정
- 페이지 구조나 영역 만들 때 사용

대표 태그: `<h1>~<h6>`, `<p>`, `<div>`, `<ul>`, `<ol>`, `<li>`, `<table>`, `<form>`

### 인라인 요소 (Inline Element)

- 내용 크기만큼만 영역 차지
- 공간이 있으면 같은 줄에 배치
- width, height 적용 제한
- 문장 안에서 특정 부분 꾸밀 때 사용

대표 태그: `<span>`, `<a>`, `<img>`, `<strong>`, `<em>`, `<b>`, `<u>`, `<mark>`

---

## 컨테이너 태그 (div / span)

### div (블록 컨테이너)

```html
<div>
    <h1>공지사항</h1>
    <p>공지사항 내용입니다.</p>
</div>

<div>
    <h2>오늘의 메뉴</h2>
    <p>짜장면 곱배기</p>
</div>
```

- 여러 요소를 하나로 묶어 관리
- CSS 스타일, 레이아웃에 활용
- 페이지 영역(헤더/메뉴/본문/사이드바/푸터) 구분

### span (인라인 컨테이너)

```html
<p>오늘 날씨는 <span style="color: red;">맑음</span>입니다.</p>
```

- 문장이나 글자의 일부를 묶을 때 사용
- CSS로 일부에만 스타일 적용

### div vs span 비교

| 구분 | div | span |
|------|-----|------|
| 요소 종류 | 블록 요소 | 인라인 요소 |
| 차지하는 공간 | 한 줄 전체 | 필요한 공간만 |
| 자동 줄바꿈 | 발생 | 발생 안 함 |
| 주요 용도 | 큰 영역/여러 요소 묶음 | 문장/글자 일부 묶음 |

---

## 전역 속성 (Global Attributes)

모든 HTML 태그에서 공통으로 사용 가능한 속성

| 속성 | 설명 |
|------|------|
| `id` | 요소에 고유한 이름 부여 (페이지 내 유일) |
| `class` | 요소를 그룹별로 묶는 식별자 (여러 개 사용 가능) |
| `style` | 인라인 CSS 스타일 적용 |
| `title` | 마우스 오버 시 툴팁 표시 |

```html
<p id="intro" class="highlight" style="color: blue;" title="소개 문단">
    안녕하세요!
</p>
```

---

## 이미지 태그 (img)

```html
<!-- 기본 형태 -->
<img src="경로/파일명.jpg" alt="이미지 설명">

<!-- 크기 지정 -->
<img src="./images/photo.jpg" alt="사진" width="500" height="300">

<!-- 외부 URL -->
<img src="https://example.com/image.png" alt="외부 이미지">
```

| 속성 | 설명 |
|------|------|
| `src` | 이미지 파일 경로 (URL) |
| `alt` | 이미지 로드 실패 시 대체 텍스트, 시각장애인 음성 인식용 |
| `width` | 이미지 너비 (px 단위) |
| `height` | 이미지 높이 (px 단위) |

---

## 링크 태그 (a)

```html
<!-- 기본 링크 -->
<a href="https://www.naver.com">네이버로 이동</a>

<!-- 새 탭에서 열기 -->
<a href="https://www.google.com" target="_blank">구글 (새 탭)</a>

<!-- 같은 탭에서 열기 -->
<a href="https://www.naver.com" target="_self">네이버 (같은 탭)</a>

<!-- 이미지에 링크 걸기 -->
<a href="https://www.naver.com" target="_blank">
    <img src="./images/naver.jpg" alt="네이버 로고" title="네이버 이동" width="200">
</a>
```

| 속성 | 설명 |
|------|------|
| `href` | 이동할 URL (HyperLink Reference) |
| `target="_blank"` | 새 탭에서 열기 |
| `target="_self"` | 현재 탭에서 열기 (기본값) |
| `title` | 마우스 오버 시 툴팁 |

---

## 입력 태그 (input)

기본 인라인 단일 태그. type 속성에 따라 다양한 입력 필드 생성.

```html
<!-- 텍스트 입력 -->
<input type="text" name="username" placeholder="아이디" autofocus>

<!-- 비밀번호 (입력 내용 숨김) -->
<input type="password" name="password" placeholder="비밀번호">

<!-- 버튼 -->
<input type="button" value="로그인">
<input type="submit" value="제출">
<input type="reset" value="초기화">

<!-- 기타 타입 -->
<input type="color">           <!-- 색상 선택 -->
<input type="date">            <!-- 날짜 선택 -->
<input type="number" min="0" max="100">  <!-- 숫자 입력 -->
<input type="range" min="0" max="100" step="5">  <!-- 슬라이더 -->
<input type="email" placeholder="example@email.com">  <!-- 이메일 -->
<input type="radio" name="gender" value="M"> 남성  <!-- 라디오 버튼 -->
<input type="checkbox" name="agree" value="yes"> 동의  <!-- 체크박스 -->
```

| 속성 | 설명 |
|------|------|
| `type` | 입력 필드 유형 (기본값: text) |
| `name` | 서버로 전송될 데이터 식별자 |
| `placeholder` | 입력 전 안내 텍스트 (회색) |
| `autofocus` | 페이지 로드 시 자동 포커스 |
| `required` | 필수 입력 항목 |
| `readonly` | 읽기 전용 (수정 불가) |
| `value` | 기본값 또는 버튼 텍스트 |
| `maxlength` | 최대 입력 글자 수 |
| `size` | 입력창 표시 크기 |

### select 드롭다운

```html
<select name="menu">
    <option value="" selected disabled>-- 선택하세요 --</option>
    <option value="hamburger">햄버거</option>
    <option value="pasta">파스타</option>
    <option value="pizza">피자</option>
</select>

<!-- 다중 선택 -->
<select name="menu" multiple>
    <option value="hamburger">햄버거</option>
    <option value="pasta">파스타</option>
</select>
```

### form 태그 (데이터 서버 전송)

```html
<form action="membership.html" method="get">
    아이디: <input type="text" name="id" placeholder="아이디" required autofocus><br><br>
    비밀번호: <input type="password" name="password" placeholder="비밀번호" required><br><br>
    이름: <input type="text" name="name" placeholder="이름" required><br><br>
    성별:
        <input type="radio" name="gender" value="남성"> 남성
        <input type="radio" name="gender" value="여성"> 여성<br><br>
    이메일: <input type="email" name="email" placeholder="example@email.com"><br><br>
    관심분야:
        <input type="checkbox" name="interest" value="네트워크"> 네트워크
        <input type="checkbox" name="interest" value="리눅스"> 리눅스<br><br>
    <input type="submit" value="회원가입">
    <input type="reset" value="다시 작성">
</form>
```

| form 속성 | 설명 |
|---------|------|
| `action` | 데이터를 전송할 서버 URL |
| `method="get"` | URL에 데이터 포함 (주소창에 노출) |
| `method="post"` | 본문에 데이터 포함 (보안상 유리) |

---

## 목록 태그 (ul / ol / li)

### 순서 없는 목록 (ul)

```html
<ul>
    <li>사과</li>
    <li>바나나</li>
    <li>포도</li>
</ul>
```

### 순서 있는 목록 (ol)

```html
<ol>
    <li>첫 번째</li>
    <li>두 번째</li>
    <li>세 번째</li>
</ol>
```

### 중첩 목록

```html
<ul>
    <li>과일
        <ul>
            <li>사과</li>
            <li>바나나</li>
        </ul>
    </li>
    <li>채소
        <ul>
            <li>당근</li>
            <li>브로콜리</li>
        </ul>
    </li>
</ul>
```

| 태그 | 설명 |
|------|------|
| `<ul>` | 순서 없는 목록 (Unordered List) — 기본 점(●) |
| `<ol>` | 순서 있는 목록 (Ordered List) — 번호(1, 2, 3...) |
| `<li>` | 목록 항목 (List Item) — ul/ol 안에서만 사용 |

---

## 테이블 태그 (table)

```html
<table border="1">
    <thead>
        <tr>
            <th>이름</th>
            <th>직무</th>
            <th>급여</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>홍길동</td>
            <td>개발자</td>
            <td>3,000,000</td>
        </tr>
        <tr>
            <td>김철수</td>
            <td>디자이너</td>
            <td>2,500,000</td>
        </tr>
    </tbody>
</table>
```

### 셀 병합

```html
<!-- colspan: 열(가로) 병합 -->
<td colspan="2">2칸 가로 병합</td>

<!-- rowspan: 행(세로) 병합 -->
<td rowspan="3">3칸 세로 병합</td>
```

| 태그 | 설명 |
|------|------|
| `<table>` | 테이블 시작 |
| `<thead>` | 테이블 헤더 행 그룹 |
| `<tbody>` | 테이블 본문 행 그룹 |
| `<tr>` | 테이블 행 (Table Row) |
| `<th>` | 헤더 셀 (굵게, 가운데 정렬) |
| `<td>` | 데이터 셀 |
| `colspan` | 열 병합 속성 |
| `rowspan` | 행 병합 속성 |

---

## 시맨틱 태그 (Semantic Tag)

의미 있는 태그 — 검색엔진 최적화(SEO)와 접근성 향상.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>시맨틱 구조</title>
</head>
<body>
    <header>
        <h1>사이트 제목</h1>
        <nav>
            <ul>
                <li><a href="#">홈</a></li>
                <li><a href="#">소개</a></li>
                <li><a href="#">문의</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section>
            <h2>주요 섹션</h2>
            <article>
                <h3>게시글 제목</h3>
                <p>게시글 내용입니다.</p>
            </article>
        </section>

        <aside>
            <p>사이드바 (광고, 관련 링크 등)</p>
        </aside>
    </main>

    <footer>
        <p>Copyright 2024. All rights reserved.</p>
    </footer>
</body>
</html>
```

| 태그 | 역할 |
|------|------|
| `<header>` | 페이지 또는 섹션의 머리말 |
| `<nav>` | 사이트 내 주요 탐색 메뉴 |
| `<main>` | 페이지 핵심 콘텐츠 (페이지당 1개) |
| `<section>` | 주제별 콘텐츠 구역 |
| `<article>` | 독립적으로 배포 가능한 콘텐츠 (뉴스, 블로그 글) |
| `<aside>` | 본문과 간접적으로 관련된 내용 (사이드바) |
| `<footer>` | 페이지 또는 섹션의 바닥글 |

### div vs 시맨틱 태그

| 구분 | div | 시맨틱 태그 |
|------|-----|------------|
| 의미 | 없음 (범용 컨테이너) | 역할 명확히 표현 |
| SEO | 불리 | 유리 |
| 접근성 | 낮음 | 높음 (스크린리더 지원) |
| 가독성 | 낮음 | 높음 |

---

## 관련 페이지

- [Home.md](Home) — System Wiki 홈
