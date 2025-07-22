# OpenMarketService 개발 가이드

## 📋 목차
1. [프로젝트 개요](#프로젝트-개요)
2. [코드 컨벤션](#코드-컨벤션)
3. [커밋 컨벤션](#커밋-컨벤션)
4. [PR 템플릿과 사용법](#pr-템플릿과-사용법)
5. [개발 워크플로우](#개발-워크플로우)

---

## 🚀 프로젝트 개요

### 기술 스택
- **HTML5**: 시맨틱 마크업
- **CSS3 + Sass**: 스타일링 및 전처리기
- **JavaScript (ES6+)**: 인터랙션 및 로직
- **Git/GitHub**: 버전 관리 및 협업

### 팀 구성
- 프론트엔드 개발자 3명
- 주니어 개발자 포함으로 상세한 가이드 제공

---

## 🎨 코드 컨벤션

> Google Style Guide를 기반으로 한 프론트엔드 코드 컨벤션입니다.

### 📁 파일/폴더 구조

```
OpenMarketService/
├── assets/                 # 정적 자원
│   ├── images/             # 이미지 파일
│   ├── icons/              # 아이콘 파일
│   └── fonts/              # 폰트 파일
├── css/                    # 컴파일된 CSS 파일
├── scss/                   # Sass 소스 파일
│   ├── abstracts/          # 변수, 믹스인, 함수
│   │   ├── _variables.scss
│   │   ├── _mixins.scss
│   │   └── _functions.scss
│   ├── base/               # 기본 스타일
│   │   ├── _reset.scss
│   │   ├── _typography.scss
│   │   └── _base.scss
│   ├── components/         # 컴포넌트별 스타일
│   │   ├── _buttons.scss
│   │   ├── _cards.scss
│   │   ├── _forms.scss
│   │   └── _navigation.scss
│   ├── layout/             # 레이아웃 스타일
│   │   ├── _header.scss
│   │   ├── _footer.scss
│   │   ├── _sidebar.scss
│   │   └── _grid.scss
│   ├── pages/              # 페이지별 스타일
│   │   ├── _home.scss
│   │   ├── _product.scss
│   │   └── _cart.scss
│   └── main.scss           # 메인 Sass 파일
├── js/                     # JavaScript 파일
│   ├── components/         # 컴포넌트별 JS
│   │   ├── header.js
│   │   ├── productCard.js
│   │   └── cart.js
│   ├── pages/              # 페이지별 JS
│   │   ├── home.js
│   │   ├── product.js
│   │   └── checkout.js
│   ├── utils/              # 유틸리티 함수
│   │   ├── api.js
│   │   ├── helpers.js
│   │   └── constants.js
│   └── main.js             # 메인 JS 파일
├── pages/                  # HTML 페이지
│   ├── home.html
│   ├── product.html
│   ├── cart.html
│   └── checkout.html
└── index.html              # 메인 페이지
```

### 🏷️ 파일 네이밍 컨벤션

#### HTML 파일
- **kebab-case** 사용
- 의미 있는 이름 사용

```
✅ Good
product-detail.html
user-profile.html
shopping-cart.html

❌ Bad
ProductDetail.html
userprofile.html
shoppingCart.html
```

#### CSS/Sass 파일
- **kebab-case** 사용
- Sass 파일은 언더스코어(_)로 시작 (partial files)

```
✅ Good
_product-card.scss
_user-profile.scss
main.scss

❌ Bad
ProductCard.scss
userProfile.scss
_Main.scss
```

#### JavaScript 파일
- **camelCase** 사용
- 파일 역할을 명확히 표현

```
✅ Good
productCard.js
userProfile.js
apiHelpers.js

❌ Bad
product-card.js
UserProfile.js
api_helpers.js
```

### 📝 HTML 컨벤션 (Google Style Guide 기반)

#### 기본 원칙
- **시맨틱 HTML** 사용
- **2칸 들여쓰기** 사용
- **소문자** 사용
- **따옴표는 쌍따옴표("")** 사용

#### HTML 구조 예시
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>OpenMarket - 상품명</title>
  <link rel="stylesheet" href="css/main.css">
</head>
<body>
  <!-- 헤더 -->
  <header class="header">
    <nav class="header__nav">
      <ul class="nav__list">
        <li class="nav__item">
          <a href="#" class="nav__link">홈</a>
        </li>
      </ul>
    </nav>
  </header>

  <!-- 메인 콘텐츠 -->
  <main class="main">
    <section class="product-section">
      <article class="product-card">
        <img src="assets/images/product1.jpg" alt="상품명" class="product-card__image">
        <div class="product-card__content">
          <h2 class="product-card__title">상품명</h2>
          <p class="product-card__price">29,900원</p>
          <button type="button" class="btn btn--primary">장바구니 담기</button>
        </div>
      </article>
    </section>
  </main>

  <!-- 푸터 -->
  <footer class="footer">
    <p class="footer__copyright">&copy; 2024 OpenMarket. All rights reserved.</p>
  </footer>

  <script src="js/main.js"></script>
</body>
</html>
```

#### HTML 작성 규칙

1. **들여쓰기**: 2칸 공백
```html
✅ Good
<div class="container">
  <div class="content">
    <p>내용</p>
  </div>
</div>

❌ Bad
<div class="container">
    <div class="content">
        <p>내용</p>
    </div>
</div>
```

2. **속성 순서**
```html
✅ Good
<input type="text" 
       id="username" 
       class="form__input" 
       name="username" 
       placeholder="사용자명을 입력하세요"
       required>

❌ Bad
<input required class="form__input" name="username" type="text" id="username">
```

3. **Boolean 속성**
```html
✅ Good
<input type="checkbox" checked>
<button disabled>제출</button>

❌ Bad
<input type="checkbox" checked="checked">
<button disabled="disabled">제출</button>
```

### 🎨 CSS/Sass 컨벤션 (Google Style Guide 기반)

#### BEM 방법론 사용
```css
/* Block__Element--Modifier */
.product-card { }
.product-card__image { }
.product-card__title { }
.product-card--featured { }
.product-card__button--disabled { }
```

#### CSS 작성 규칙

1. **들여쓰기**: 2칸 공백
2. **속성 선언 순서**:
   - Position (position, top, right, bottom, left, z-index)
   - Box Model (display, width, height, margin, padding, border)
   - Typography (font, color, text-align, line-height)
   - Visual (background, border-radius, box-shadow)
   - Animation (transition, animation)

```css
✅ Good
.product-card {
  position: relative;
  display: flex;
  width: 300px;
  height: 400px;
  margin: 20px;
  padding: 16px;
  font-size: 16px;
  color: #333;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;
}

❌ Bad
.product-card {
  color: #333;
  width: 300px;
  background-color: #fff;
  position: relative;
  transition: transform 0.2s ease;
  font-size: 16px;
  /* 순서가 뒤섞여 있음 */
}
```

#### Sass 변수 및 믹스인

```scss
// _variables.scss
// Colors
$primary-color: #007bff;
$secondary-color: #6c757d;
$success-color: #28a745;
$warning-color: #ffc107;
$error-color: #dc3545;

// Typography
$font-family-base: 'Noto Sans KR', sans-serif;
$font-size-base: 16px;
$font-weight-normal: 400;
$font-weight-bold: 700;

// Spacing
$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 16px;
$spacing-lg: 24px;
$spacing-xl: 32px;

// Breakpoints
$breakpoint-mobile: 480px;
$breakpoint-tablet: 768px;
$breakpoint-desktop: 1024px;

// _mixins.scss
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

@mixin respond-to($breakpoint) {
  @if $breakpoint == mobile {
    @media (max-width: $breakpoint-mobile) { @content; }
  }
  @if $breakpoint == tablet {
    @media (max-width: $breakpoint-tablet) { @content; }
  }
  @if $breakpoint == desktop {
    @media (min-width: $breakpoint-desktop) { @content; }
  }
}

@mixin button-style($bg-color, $text-color) {
  padding: $spacing-sm $spacing-md;
  font-weight: $font-weight-bold;
  background-color: $bg-color;
  color: $text-color;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
  
  &:hover {
    background-color: darken($bg-color, 10%);
  }
}
```

#### 컴포넌트 스타일 예시

```scss
// _product-card.scss
.product-card {
  @include flex-center;
  flex-direction: column;
  width: 100%;
  max-width: 300px;
  padding: $spacing-md;
  background-color: $white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease;

  &:hover {
    transform: translateY(-4px);
  }

  &__image {
    width: 100%;
    height: 200px;
    margin-bottom: $spacing-md;
    object-fit: cover;
    border-radius: 4px;
  }

  &__content {
    width: 100%;
    text-align: center;
  }

  &__title {
    margin-bottom: $spacing-sm;
    font-size: 18px;
    font-weight: $font-weight-bold;
    color: $text-color-primary;
  }

  &__price {
    margin-bottom: $spacing-md;
    font-size: 20px;
    font-weight: $font-weight-bold;
    color: $primary-color;
  }

  &__button {
    @include button-style($primary-color, $white);
    width: 100%;
  }

  // 반응형
  @include respond-to(mobile) {
    max-width: 100%;
    margin-bottom: $spacing-md;
  }

  // 상태별 스타일
  &--featured {
    border: 2px solid $primary-color;
  }

  &--sold-out {
    opacity: 0.6;
    
    .product-card__button {
      @include button-style($secondary-color, $white);
      cursor: not-allowed;
    }
  }
}
```

### 💻 JavaScript 컨벤션 (Google Style Guide 기반)

#### 기본 원칙
- **ES6+** 문법 사용
- **camelCase** 네이밍
- **2칸 들여쓰기**
- **세미콜론(;)** 필수
- **const/let** 사용 (var 금지)

#### 변수 선언

```javascript
✅ Good
const API_BASE_URL = 'https://api.openmarket.com';
const productList = [];
let currentPage = 1;
let isLoading = false;

// 객체
const productData = {
  id: 1,
  name: '상품명',
  price: 29900,
  category: 'electronics'
};

// 배열
const categories = ['전자제품', '의류', '도서', '생활용품'];

❌ Bad
var ProductList = [];
var current_page = 1;
var IsLoading = false;
```

#### 함수 선언

```javascript
✅ Good
// 함수 선언문
function calculateTotalPrice(items) {
  return items.reduce((total, item) => total + item.price, 0);
}

// 화살표 함수
const formatPrice = (price) => {
  return new Intl.NumberFormat('ko-KR', {
    style: 'currency',
    currency: 'KRW'
  }).format(price);
};

// 비동기 함수
async function fetchProducts() {
  try {
    const response = await fetch(`${API_BASE_URL}/products`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('상품 조회 실패:', error);
    throw error;
  }
}

❌ Bad
function Calculate_Total_Price(items) {
  var total = 0;
  for (var i = 0; i < items.length; i++) {
    total += items[i].price;
  }
  return total;
}
```

#### 클래스 선언

```javascript
✅ Good
class ProductCard {
  constructor(productData) {
    this.id = productData.id;
    this.name = productData.name;
    this.price = productData.price;
    this.imageUrl = productData.imageUrl;
  }

  render() {
    return `
      <article class="product-card" data-product-id="${this.id}">
        <img src="${this.imageUrl}" alt="${this.name}" class="product-card__image">
        <div class="product-card__content">
          <h3 class="product-card__title">${this.name}</h3>
          <p class="product-card__price">${formatPrice(this.price)}</p>
          <button type="button" class="product-card__button btn btn--primary">
            장바구니 담기
          </button>
        </div>
      </article>
    `;
  }

  addToCart() {
    // 장바구니 추가 로직
    console.log(`${this.name}을(를) 장바구니에 추가했습니다.`);
  }
}

❌ Bad
function productCard(data) {
  this.ID = data.id;
  this.NAME = data.name;
  // 생성자 함수 사용 시 대문자로 시작해야 함
}
```

#### 모듈 패턴

```javascript
// utils/api.js
export const API_ENDPOINTS = {
  PRODUCTS: '/products',
  CATEGORIES: '/categories',
  USERS: '/users'
};

export async function apiRequest(endpoint, options = {}) {
  const defaultOptions = {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json'
    }
  };

  try {
    const response = await fetch(`${API_BASE_URL}${endpoint}`, {
      ...defaultOptions,
      ...options
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error('API 요청 실패:', error);
    throw error;
  }
}

// components/productCard.js
import { formatPrice } from '../utils/helpers.js';

export class ProductCard {
  // 클래스 구현
}
```

#### 이벤트 처리

```javascript
✅ Good
class CartManager {
  constructor() {
    this.cart = [];
    this.init();
  }

  init() {
    this.bindEvents();
    this.loadCartFromStorage();
  }

  bindEvents() {
    // 이벤트 위임 사용
    document.addEventListener('click', (event) => {
      if (event.target.matches('.product-card__button')) {
        this.handleAddToCart(event);
      }
      
      if (event.target.matches('.cart-item__remove')) {
        this.handleRemoveFromCart(event);
      }
    });
  }

  handleAddToCart(event) {
    const productCard = event.target.closest('.product-card');
    const productId = productCard.dataset.productId;
    
    this.addToCart(productId);
    this.updateCartUI();
  }

  addToCart(productId) {
    // 장바구니 추가 로직
  }

  updateCartUI() {
    // UI 업데이트 로직
  }
}

❌ Bad
// 모든 버튼에 개별 이벤트 리스너 추가
document.querySelectorAll('.product-card__button').forEach(button => {
  button.onclick = function() {
    // 이벤트 처리
  };
});
```

#### 주석 작성

```javascript
/**
 * 상품 목록을 필터링하고 정렬합니다.
 * @param {Array} products - 상품 배열
 * @param {Object} filters - 필터 옵션
 * @param {string} filters.category - 카테고리
 * @param {number} filters.minPrice - 최소 가격
 * @param {number} filters.maxPrice - 최대 가격
 * @param {string} sortBy - 정렬 기준 ('price', 'name', 'date')
 * @returns {Array} 필터링되고 정렬된 상품 배열
 */
function filterAndSortProducts(products, filters, sortBy = 'name') {
  // 필터링 로직
  let filteredProducts = products.filter(product => {
    // 카테고리 필터
    if (filters.category && product.category !== filters.category) {
      return false;
    }
    
    // 가격 필터
    if (filters.minPrice && product.price < filters.minPrice) {
      return false;
    }
    
    if (filters.maxPrice && product.price > filters.maxPrice) {
      return false;
    }
    
    return true;
  });

  // 정렬 로직
  return filteredProducts.sort((a, b) => {
    switch (sortBy) {
      case 'price':
        return a.price - b.price;
      case 'name':
        return a.name.localeCompare(b.name);
      case 'date':
        return new Date(b.createdAt) - new Date(a.createdAt);
      default:
        return 0;
    }
  });
}
```

---

## 📚 커밋 컨벤션

> Angular/Conventional Commits를 기반으로 한 커밋 컨벤션입니다.

### 🌿 브랜치 전략 (GitHub Flow)

프론트엔드 팀의 특성과 프로젝트 규모를 고려하여 **GitHub Flow**를 채택합니다.

#### 브랜치 구조
```
main (기본 브랜치)
├── feature/header-navigation
├── feature/product-list
├── feature/shopping-cart
├── hotfix/cart-calculation-bug
└── design/responsive-layout
```

#### 브랜치 네이밍 컨벤션

```
✅ Good
feature/user-authentication
feature/product-search
design/mobile-responsive
hotfix/cart-total-calculation
refactor/sass-structure

❌ Bad
feature-user-auth
design_mobile
fix-bug
새로운기능
```

| 접두사 | 설명 | 예시 |
|--------|------|------|
| `feature/` | 새로운 기능 개발 | `feature/product-filter` |
| `design/` | 디자인/스타일링 작업 | `design/product-card-layout` |
| `hotfix/` | 긴급 버그 수정 | `hotfix/cart-price-error` |
| `refactor/` | 코드 리팩토링 | `refactor/javascript-modules` |
| `docs/` | 문서 작업 | `docs/readme-update` |

#### 브랜치 워크플로우

1. **main에서 새 브랜치 생성**
```bash
git checkout main
git pull origin main
git checkout -b feature/product-search
```

2. **작업 후 커밋**
```bash
git add .
git commit -m "feat(search): 상품 검색 기능 구현"
```

3. **Push 및 PR 생성**
```bash
git push origin feature/product-search
# GitHub에서 PR 생성
```

4. **코드 리뷰 후 merge**
```bash
# PR 승인 후 GitHub에서 merge
git checkout main
git pull origin main
git branch -d feature/product-search
```

### 📝 커밋 메시지 형식

#### 기본 구조
```
<타입>(<스코프>): <제목>

<본문>

<푸터>
```

#### 커밋 타입

| 타입 | 설명 | 예시 |
|------|------|------|
| `feat` | 새로운 기능 추가 | `feat(product): 상품 상세 페이지 추가` |
| `fix` | 버그 수정 | `fix(cart): 장바구니 수량 계산 오류 수정` |
| `design` | UI/UX 디자인 변경 | `design(header): 네비게이션 메뉴 스타일 개선` |
| `style` | 코드 스타일 변경 (기능 영향 없음) | `style(css): 들여쓰기 및 공백 정리` |
| `refactor` | 코드 리팩토링 | `refactor(js): 상품 카드 컴포넌트 모듈화` |
| `docs` | 문서 수정 | `docs(readme): 설치 가이드 업데이트` |
| `test` | 테스트 관련 | `test(unit): 가격 계산 함수 테스트 추가` |
| `chore` | 빌드, 설정 파일 수정 | `chore(sass): 컴파일 설정 변경` |

#### 스코프 (Scope)

| 스코프 | 설명 | 예시 |
|--------|------|------|
| `header` | 헤더 영역 | `feat(header): 로고 및 네비게이션 추가` |
| `product` | 상품 관련 | `fix(product): 상품 이미지 로딩 오류 수정` |
| `cart` | 장바구니 관련 | `feat(cart): 수량 변경 기능 추가` |
| `user` | 사용자 관련 | `feat(user): 로그인 폼 구현` |
| `search` | 검색 관련 | `feat(search): 자동완성 기능 추가` |
| `layout` | 레이아웃 관련 | `design(layout): 반응형 그리드 시스템 구현` |
| `css` | 스타일 관련 | `style(css): 전역 스타일 정리` |
| `js` | JavaScript 관련 | `refactor(js): ES6 모듈 구조로 변경` |

#### 커밋 메시지 예시

##### 1. 기능 추가
```
feat(product): 상품 목록 필터링 기능 구현

카테고리별, 가격대별 상품 필터링 기능을 추가했습니다.
- 카테고리 드롭다운 메뉴 추가
- 가격 범위 슬라이더 구현
- 필터 적용 시 실시간 목록 업데이트
- 필터 초기화 버튼 추가

사용자가 원하는 조건에 맞는 상품을 쉽게 찾을 수 있도록
UX를 개선했습니다.

Closes #15
```

##### 2. 버그 수정
```
fix(cart): 장바구니 총 금액 계산 오류 수정

할인 적용 시 총 금액이 잘못 계산되는 버그를 수정했습니다.
할인율 계산 로직에서 소수점 처리 문제가 원인이었습니다.

- Math.round() 함수를 사용하여 올바른 반올림 처리
- 할인 금액과 최종 금액 분리 계산
- 테스트 케이스 추가

Fixes #23
```

##### 3. 디자인 변경
```
design(header): 모바일 반응형 네비게이션 구현

모바일 환경에서 더 나은 사용성을 위해 햄버거 메뉴를 구현했습니다.
- 768px 이하에서 햄버거 메뉴로 전환
- 부드러운 슬라이드 애니메이션 적용
- 메뉴 오버레이 배경 추가
- 접근성을 위한 ARIA 속성 추가

모바일 사용자의 편의성이 크게 향상되었습니다.
```

##### 4. 리팩토링
```
refactor(js): 상품 카드 컴포넌트 클래스화

재사용성과 유지보수성 향상을 위해 상품 카드를 클래스로 리팩토링했습니다.
- ProductCard 클래스 생성
- 이벤트 처리 메서드 분리
- 템플릿 렌더링 로직 모듈화
- 데이터 바인딩 방식 개선

코드의 가독성과 확장성이 크게 개선되었습니다.
```

#### 이슈 연결 방법

##### GitHub 이슈 키워드
```
Closes #123    # 이슈 완전 해결
Fixes #456     # 버그 수정
Resolves #789  # 문제 해결
Relates #101   # 관련 이슈
Refs #202      # 참조 이슈
```

##### 복수 이슈 연결
```
feat(search): 고급 검색 기능 구현

Closes #15, #16
Relates #20
```

##### 이슈 템플릿 연동 예시
```
fix(cart): 수량 0일 때 삭제 버그 수정

장바구니에서 수량을 0으로 변경했을 때 아이템이 자동으로
삭제되지 않는 문제를 수정했습니다.

**재현 단계:**
1. 장바구니에 상품 추가
2. 수량을 0으로 변경
3. 상품이 목록에 남아있음

**해결 방법:**
- 수량 변경 시 0 체크 로직 추가
- 0일 때 자동 삭제 확인 모달 표시
- 삭제 후 UI 업데이트

Fixes #45
```

---

## 🔄 PR 템플릿과 사용법

### 📋 기능 개발용 PR 템플릿

GitHub 저장소의 `.github/pull_request_template.md` 파일로 생성:

```markdown
## 🚀 기능 개발 PR

### 📝 변경 사항
<!-- 이번 PR에서 변경한 내용을 상세히 작성해주세요 -->

- [ ] 새로운 기능 구현
- [ ] 기존 기능 개선
- [ ] UI/UX 변경
- [ ] 성능 최적화
- [ ] 기타: 

### 🎯 구현된 기능
<!-- 구현한 기능을 체크리스트로 작성해주세요 -->

- [ ] 기능 1: 
- [ ] 기능 2: 
- [ ] 기능 3: 

### 📱 스크린샷 / 동영상
<!-- 변경된 UI가 있다면 스크린샷이나 동영상을 첨부해주세요 -->

#### Before (변경 전)
<!-- 변경 전 이미지 -->

#### After (변경 후)
<!-- 변경 후 이미지 -->

### 🧪 테스트
<!-- 테스트한 내용을 작성해주세요 -->

#### 테스트 환경
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Mobile (iOS/Android)

#### 테스트 시나리오
1. [ ] 기본 동작 테스트
2. [ ] 예외 상황 테스트
3. [ ] 반응형 테스트
4. [ ] 접근성 테스트

### 🔗 관련 이슈
<!-- 관련된 이슈 번호를 작성해주세요 -->

Closes #이슈번호

### 📋 체크리스트
<!-- PR 제출 전 확인사항 -->

- [ ] 코드 컨벤션을 준수했습니다
- [ ] 커밋 메시지가 컨벤션에 맞습니다
- [ ] 코드에 주석을 적절히 작성했습니다
- [ ] 불필요한 코드를 제거했습니다
- [ ] 브라우저 호환성을 확인했습니다
- [ ] 반응형 디자인을 확인했습니다
- [ ] 접근성을 고려했습니다

### 💬 리뷰어에게
<!-- 리뷰어가 특별히 확인해야 할 부분이 있다면 작성해주세요 -->

### 📚 참고 자료
<!-- 참고한 문서나 자료가 있다면 링크를 첨부해주세요 -->

---

**리뷰어: @팀원1 @팀원2**
```

### 🐛 버그 수정용 PR 템플릿

`.github/PULL_REQUEST_TEMPLATE/bug_fix.md` 파일로 생성:

```markdown
## 🐛 버그 수정 PR

### 🔍 문제 상황
<!-- 발생한 버그에 대해 상세히 설명해주세요 -->

#### 버그 설명
<!-- 어떤 버그가 발생했는지 설명 -->

#### 재현 단계
1. 
2. 
3. 

#### 예상 동작
<!-- 정상적으로 동작해야 하는 방식 -->

#### 실제 동작
<!-- 실제로 발생한 문제 상황 -->

### 🔧 해결 방법
<!-- 버그를 어떻게 수정했는지 설명해주세요 -->

#### 원인 분석
<!-- 버그가 발생한 원인 -->

#### 수정 내용
<!-- 구체적인 수정 사항 -->

- [ ] 수정 사항 1
- [ ] 수정 사항 2
- [ ] 수정 사항 3

### 📱 스크린샷 / 동영상
<!-- 버그 수정 전후 비교 -->

#### Before (수정 전)
<!-- 버그 발생 시 이미지/동영상 -->

#### After (수정 후)
<!-- 수정 완료 후 이미지/동영상 -->

### 🧪 테스트
<!-- 버그 수정을 어떻게 검증했는지 작성 -->

#### 수정 검증 방법
1. [ ] 원래 재현 단계로 버그가 해결되었는지 확인
2. [ ] 다양한 브라우저에서 테스트
3. [ ] 모바일 환경에서 테스트
4. [ ] 관련 기능에 영향이 없는지 확인

#### 추가 테스트 케이스
- [ ] 정상 케이스 테스트
- [ ] 경계값 테스트
- [ ] 예외 상황 테스트

### 🔗 관련 이슈
<!-- 관련된 버그 리포트 이슈 -->

Fixes #이슈번호

### 🚨 영향 범위
<!-- 이 수정이 다른 기능에 미칠 수 있는 영향 -->

- [ ] 수정 범위가 제한적임 (해당 기능만 영향)
- [ ] 다른 기능에 영향 가능성 있음
- [ ] 전체적인 영향 확인 필요

### 📋 체크리스트

- [ ] 버그의 근본 원인을 파악했습니다
- [ ] 비슷한 버그가 다른 곳에 있는지 확인했습니다
- [ ] 수정이 다른 기능에 영향을 주지 않는지 확인했습니다
- [ ] 코드 컨벤션을 준수했습니다
- [ ] 적절한 주석을 추가했습니다

### 💬 리뷰어에게
<!-- 리뷰어가 특별히 주의해서 봐야 할 부분 -->

---

**긴급도: [ ] 높음 [ ] 보통 [ ] 낮음**
**리뷰어: @팀원1 @팀원2**
```

### 👀 PR 리뷰 가이드라인

#### 리뷰어 역할 분담
```
주 리뷰어 (Lead Reviewer): 
- 전체적인 코드 품질 검토
- 비즈니스 로직 검증
- 최종 승인 권한

부 리뷰어 (Secondary Reviewer):
- 코드 스타일 및 컨벤션 확인
- 세부적인 구현 검토
- 테스트 및 버그 확인
```

#### 리뷰 체크포인트

##### 1. 코드 품질
```markdown
✅ 확인 사항
- [ ] 코드가 요구사항을 정확히 구현했는가?
- [ ] 코드가 읽기 쉽고 이해하기 쉬운가?
- [ ] 변수명과 함수명이 명확한가?
- [ ] 불필요한 중복 코드가 없는가?
- [ ] 에러 처리가 적절한가?
```

##### 2. 스타일 및 컨벤션
```markdown
✅ 확인 사항
- [ ] 코딩 컨벤션을 준수했는가?
- [ ] 들여쓰기와 공백이 일관성 있는가?
- [ ] HTML 시맨틱 태그를 적절히 사용했는가?
- [ ] CSS 클래스명이 BEM 방법론을 따르는가?
- [ ] JavaScript ES6+ 문법을 적절히 사용했는가?
```

##### 3. 기능 및 동작
```markdown
✅ 확인 사항
- [ ] 의도한 대로 동작하는가?
- [ ] 브라우저 호환성이 확보되었는가?
- [ ] 반응형 디자인이 적절한가?
- [ ] 접근성을 고려했는가?
- [ ] 성능에 문제가 없는가?
```

##### 4. 테스트
```markdown
✅ 확인 사항
- [ ] 기본 동작을 테스트했는가?
- [ ] 예외 상황을 고려했는가?
- [ ] 다양한 디바이스에서 테스트했는가?
- [ ] 사용자 시나리오를 검증했는가?
```

#### 리뷰 코멘트 가이드

##### 좋은 리뷰 코멘트 예시
```markdown
✅ 건설적인 피드백
💡 제안: 이 부분은 함수로 분리하면 재사용성이 높아질 것 같습니다.

🤔 질문: 이 로직에서 빈 배열일 때의 처리는 어떻게 되나요?

👍 칭찬: 반응형 처리가 매우 깔끔하게 구현되었네요!

⚠️ 개선: 이 변수명을 좀 더 명확하게 바꾸면 좋을 것 같습니다.
예시: `data` → `productList`

🐛 버그: 이 조건문에서 null 체크가 빠진 것 같습니다.
```

##### 피해야 할 리뷰 코멘트
```markdown
❌ 비건설적인 피드백
"이 코드는 별로네요." (구체적인 개선점 없음)
"다시 짜세요." (이유와 방향 제시 없음)
"틀렸습니다." (무엇이 틀렸는지 명시 없음)
```

### 📏 PR 크기 제한 가이드

#### PR 크기 기준

| 크기 | 파일 수 | 변경 라인 수 | 소요 시간 | 권장사항 |
|------|---------|--------------|-----------|----------|
| **XS** | 1-3개 | ~50줄 | 10분 이내 | ✅ 이상적 |
| **S** | 4-8개 | 51-200줄 | 30분 이내 | ✅ 좋음 |
| **M** | 9-15개 | 201-400줄 | 1시간 이내 | ⚠️ 주의 |
| **L** | 16-25개 | 401-800줄 | 2시간 이내 | ❌ 분할 권장 |
| **XL** | 25개+ | 800줄+ | 2시간+ | 🚫 반드시 분할 |

#### PR 분할 전략

##### 1. 기능별 분할
```markdown
❌ 큰 PR (잘못된 예시)
feat(ecommerce): 전체 쇼핑몰 기능 구현
- 상품 목록 페이지
- 상품 상세 페이지  
- 장바구니 기능
- 결제 시스템
- 사용자 관리

✅ 작은 PR들로 분할 (올바른 예시)
1. feat(product): 상품 목록 페이지 구현
2. feat(product): 상품 상세 페이지 구현
3. feat(cart): 장바구니 기능 구현
4. feat(payment): 결제 시스템 구현
5. feat(user): 사용자 관리 기능 구현
```

##### 2. 레이어별 분할
```markdown
✅ 레이어별 접근
1. design(layout): 기본 HTML 구조 및 레이아웃
2. design(style): CSS 스타일링 및 반응형
3. feat(interaction): JavaScript 인터랙션 구현
4. feat(api): API 연동 및 데이터 처리
```

##### 3. 컴포넌트별 분할
```markdown
✅ 컴포넌트별 접근
1. feat(header): 헤더 네비게이션 구현
2. feat(product-card): 상품 카드 컴포넌트 구현
3. feat(footer): 푸터 영역 구현
4. feat(modal): 모달 컴포넌트 구현
```

#### PR 생성 시 주의사항

##### 1. 체크리스트
```markdown
PR 생성 전 확인사항:
- [ ] 변경 사항이 하나의 논리적 단위인가?
- [ ] 커밋이 의미 있는 단위로 나뉘어져 있는가?
- [ ] 테스트를 충분히 했는가?
- [ ] 코드 컨벤션을 준수했는가?
- [ ] 문서나 주석이 필요한가?
```

##### 2. 라벨 활용
```markdown
GitHub 라벨 시스템:
🚀 feature      # 새로운 기능
🐛 bug          # 버그 수정
🎨 design       # UI/UX 개선
📚 documentation # 문서 작업
🔧 refactor     # 리팩토링
⚡ performance  # 성능 개선
🧪 test         # 테스트 관련
```

---

## 🚀 개발 워크플로우

### 📋 일일 워크플로우

#### 1. 작업 시작
```bash
# 1. 최신 main 브랜치로 업데이트
git checkout main
git pull origin main

# 2. 새 기능 브랜치 생성
git checkout -b feature/product-filter

# 3. 작업 진행
# HTML, CSS, JS 파일 수정

# 4. 변경 사항 커밋
git add .
git commit -m "feat(product): 필터링 UI 구현"

# 5. 정기적으로 push
git push origin feature/product-filter
```

#### 2. 코드 리뷰 프로세스
```markdown
1. 📝 PR 생성
   - 적절한 템플릿 선택
   - 상세한 설명 작성
   - 스크린샷 첨부
   - 리뷰어 지정

2. 👀 코드 리뷰
   - 24시간 내 리뷰 완료
   - 건설적인 피드백 제공
   - 승인 또는 변경 요청

3. 🔄 피드백 반영
   - 리뷰 코멘트 확인
   - 필요한 수정 진행
   - 추가 커밋 및 push

4. ✅ 최종 승인 및 머지
   - 모든 리뷰어 승인
   - Squash and merge 사용
   - 브랜치 삭제
```

### 🛠️ 개발 도구 설정

#### VS Code 확장 프로그램
```json
{
  "recommendations": [
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-html-languageservice",
    "ms-vscode.vscode-css-languageservice",
    "ms-vscode.vscode-javascript-languageservice",
    "robinbentley.sass-indented",
    "ritwickdey.liveserver"
  ]
}
```

#### Prettier 설정 (.prettierrc)
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "arrowParens": "avoid"
}
```

#### 폴더별 설정 (.vscode/settings.json)
```json
{
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.detectIndentation": false,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.organizeImports": true
  },
  "html.format.indentInnerHtml": true,
  "css.format.enable": true,
  "scss.format.enable": true,
  "javascript.format.enable": true
}
```

### 📚 유용한 리소스

#### 참고 문서
- [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html)
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
- [BEM Methodology](http://getbem.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

#### 도구 및 라이브러리
- [Sass Documentation](https://sass-lang.com/documentation)
- [MDN Web Docs](https://developer.mozilla.org/)
- [Can I Use](https://caniuse.com/) - 브라우저 호환성 확인
- [Prettier](https://prettier.io/) - 코드 포매터
- [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) - 개발 서버

---

## 📞 문의 및 도움

### 🤝 팀 내 문의
- **코드 리뷰 관련**: @리드개발자
- **디자인 관련**: @디자인담당자  
- **Git/GitHub 관련**: @시니어개발자
- **일반 질문**: 팀 Slack 채널

### 📖 추가 학습 자료
- [프론트엔드 개발자 로드맵](https://roadmap.sh/frontend)
- [JavaScript ES6+ 가이드](https://github.com/DrkSephy/es6-cheatsheet)
- [CSS Grid/Flexbox 가이드](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Git 명령어 치트시트](https://education.github.com/git-cheat-sheet-education.pdf)
