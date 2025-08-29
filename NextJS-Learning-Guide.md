# Next.js 단계별 학습 가이드

> 이 가이드는 TypeScript와 Next.js를 처음 접하는 분들을 위한 단계별 학습자료입니다.  
> 익명 게시판 '단편' 프로젝트를 통해 실제 코드를 이해해보세요!

## 📚 학습 순서

1. [1단계: Next.js와 React 기초 이해](#1단계-nextjs와-react-기초-이해)
2. [2단계: 컴포넌트 만들기](#2단계-컴포넌트-만들기)
3. [3단계: Props로 데이터 전달하기](#3단계-props로-데이터-전달하기)
4. [4단계: 상태(State) 관리하기](#4단계-상태state-관리하기)
5. [5단계: 이벤트 처리하기](#5단계-이벤트-처리하기)
6. [6단계: 컴포넌트 간 소통하기](#6단계-컴포넌트-간-소통하기)
7. [7단계: 스타일링 이해하기](#7단계-스타일링-이해하기)
8. [8단계: 프로젝트 전체 구조](#8단계-프로젝트-전체-구조)

---

## 1단계: Next.js와 React 기초 이해

### 🤔 Next.js가 뭔가요?

Next.js는 React를 기반으로 한 웹 개발 프레임워크입니다. 쉽게 말해서:
- **React**: 웹페이지를 만드는 도구
- **Next.js**: React를 더 쉽고 강력하게 사용할 수 있게 해주는 도구

### 🏠 프로젝트 구조 살펴보기

우리 프로젝트의 폴더 구조:
```
my-app/
├── app/                 # 페이지들이 들어있는 폴더
│   ├── layout.tsx      # 전체 페이지 틀
│   ├── page.tsx        # 메인 페이지
│   └── globals.css     # 전체 스타일
├── components/         # 재사용 가능한 부품들
│   ├── PostForm.tsx    # 글 작성 폼
│   ├── PostList.tsx    # 글 목록
│   └── PostItem.tsx    # 개별 글
└── types.ts           # 데이터 구조 정의
```

### 💡 React의 핵심 개념

React는 **컴포넌트**라는 작은 부품들을 조합해서 웹페이지를 만듭니다.

```javascript
// 간단한 컴포넌트 예시
function Welcome() {
  return <h1>안녕하세요!</h1>;
}
```

### 📝 JSX란?

JSX는 JavaScript 안에서 HTML을 쓸 수 있게 해주는 문법입니다.

```jsx
// JSX 예시 - HTML처럼 보이지만 JavaScript입니다!
function MyComponent() {
  return (
    <div>
      <h1>제목</h1>
      <p>내용</p>
    </div>
  );
}
```

---

## 2단계: 컴포넌트 만들기

### 🧩 컴포넌트는 LEGO 블록 같아요

우리 프로젝트에서 `PostItem.tsx`를 살펴보세요:

```tsx
// PostItem.tsx - 하나의 게시글을 보여주는 컴포넌트
export default function PostItem() {
  return (
    <div>
      <p>게시글 내용이 여기에 표시됩니다</p>
      <div>작성 시간</div>
      <div>댓글 개수</div>
    </div>
  );
}
```

### 🔄 컴포넌트 재사용

같은 컴포넌트를 여러 번 사용할 수 있어요:

```tsx
// PostList.tsx
function PostList() {
  return (
    <div>
      <PostItem />  {/* 첫 번째 게시글 */}
      <PostItem />  {/* 두 번째 게시글 */}
      <PostItem />  {/* 세 번째 게시글 */}
    </div>
  );
}
```

### 💻 실습: 간단한 컴포넌트 이해하기

우리 프로젝트의 `app/page.tsx`를 보세요:

```tsx
export default function Home() {
  return (
    <div>
      <h1>단편</h1>
      <PostForm />    {/* 글 작성 폼 */}
      <PostList />    {/* 글 목록 */}
    </div>
  );
}
```

이것은 메인 페이지 컴포넌트입니다. `PostForm`과 `PostList`라는 다른 컴포넌트들을 조합해서 만들어졌어요!

> 💡 **TypeScript 참고**: 함수 앞의 `export default`는 이 함수를 다른 파일에서 사용할 수 있게 해줍니다.

---

## 3단계: Props로 데이터 전달하기

### 📦 Props는 택배 상자 같아요

Props는 부모 컴포넌트에서 자식 컴포넌트로 데이터를 전달하는 방법입니다.

### 🎁 Props 받기

우리 프로젝트에서 `PostItem`이 어떻게 데이터를 받는지 보세요:

```tsx
// PostItem.tsx
interface PostItemProps {
  post: Post;  // 게시글 데이터
  onDelete: (postId: string, password: string) => void;  // 삭제 함수
}

export default function PostItem({ post, onDelete }: PostItemProps) {
  return (
    <div>
      <p>{post.content}</p>  {/* 게시글 내용 표시 */}
      <div>{post.createdAt}</div>  {/* 작성 시간 표시 */}
      <button onClick={() => onDelete(post.id, 'password')}>
        삭제
      </button>
    </div>
  );
}
```

### 📮 Props 보내기

부모 컴포넌트에서는 이렇게 데이터를 보냅니다:

```tsx
// PostList.tsx
export default function PostList({ posts, onDelete }) {
  return (
    <div>
      {posts.map((post) => (
        <PostItem 
          key={post.id}
          post={post}           // 게시글 데이터 전달
          onDelete={onDelete}   // 삭제 함수 전달
        />
      ))}
    </div>
  );
}
```

### 🔍 이해하기

1. `PostList`는 여러 개의 `PostItem`을 만듭니다
2. 각 `PostItem`에게 필요한 데이터(`post`)와 함수(`onDelete`)를 전달합니다
3. `PostItem`은 받은 데이터를 화면에 표시합니다

> 💡 **TypeScript 참고**: `interface PostItemProps`는 이 컴포넌트가 어떤 props를 받는지 정의합니다. [TypeScript 참고 자료의 인터페이스 섹션](TypeScript-Reference.md#인터페이스-interface)을 확인하세요!

---

## 4단계: 상태(State) 관리하기

### 🔄 상태란 무엇인가요?

상태(State)는 컴포넌트가 기억하고 있는 값입니다. 예를 들어:
- 입력창에 입력된 텍스트
- 게시글 목록
- 로딩 중인지 여부

### 📝 useState 사용하기

우리 프로젝트의 `PostForm.tsx`를 보세요:

```tsx
import { useState } from 'react';

export default function PostForm() {
  // 상태 선언: [현재값, 값을 변경하는 함수] = useState(초기값)
  const [content, setContent] = useState('');      // 글 내용
  const [password, setPassword] = useState('');    // 비밀번호
  const [isExpanded, setIsExpanded] = useState(false); // 폼 펼침 여부

  return (
    <form>
      <textarea 
        value={content}                           // 현재 상태값 표시
        onChange={(e) => setContent(e.target.value)} // 값이 변경되면 상태 업데이트
        placeholder="무엇을 생각하고 계신가요?"
      />
      <input 
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="비밀번호"
      />
    </form>
  );
}
```

### 🔄 상태 변경의 흐름

1. 사용자가 입력창에 글자를 입력
2. `onChange` 이벤트 발생
3. `setContent` 함수가 호출되어 상태 업데이트
4. 컴포넌트가 다시 렌더링됨
5. 새로운 값이 화면에 표시됨

### 📊 복잡한 상태 관리

메인 페이지에서 게시글 목록을 관리하는 방법:

```tsx
// app/page.tsx
export default function Home() {
  // 게시글 배열을 상태로 관리
  const [posts, setPosts] = useState<Post[]>([
    {
      id: '1',
      content: '첫 번째 게시글',
      password: '1234',
      createdAt: new Date(),
      comments: []
    }
  ]);

  // 새 게시글 추가 함수
  const handleAddPost = (content: string, password: string) => {
    const newPost = {
      id: Date.now().toString(),
      content,
      password,
      createdAt: new Date(),
      comments: []
    };
    
    // 기존 배열에 새 게시글을 앞에 추가
    setPosts(prevPosts => [newPost, ...prevPosts]);
  };

  return (
    <div>
      <PostForm onSubmit={handleAddPost} />
      <PostList posts={posts} />
    </div>
  );
}
```

> 💡 **TypeScript 참고**: `useState<Post[]>`에서 `<Post[]>`는 제네릭 문법입니다. [TypeScript 참고 자료의 제네릭 섹션](TypeScript-Reference.md#제네릭)을 확인하세요!

---

## 5단계: 이벤트 처리하기

### 🖱️ 이벤트란?

이벤트는 사용자가 웹페이지와 상호작용할 때 발생하는 일들입니다:
- 버튼 클릭
- 입력창에 타이핑
- 폼 제출

### 📝 폼 제출 이벤트

`PostForm.tsx`에서 폼 제출을 처리하는 방법:

```tsx
export default function PostForm({ onSubmit }) {
  const [content, setContent] = useState('');
  const [password, setPassword] = useState('');

  // 폼 제출 이벤트 처리 함수
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault(); // 페이지 새로고침 방지
    
    // 입력값 검증
    if (!content.trim()) {
      alert('내용을 입력해주세요.');
      return;
    }
    
    if (!password.trim()) {
      alert('비밀번호를 입력해주세요.');
      return;
    }

    // 부모 컴포넌트에 데이터 전달
    onSubmit(content.trim(), password.trim());
    
    // 입력창 초기화
    setContent('');
    setPassword('');
  };

  return (
    <form onSubmit={handleSubmit}>  {/* 이벤트 핸들러 연결 */}
      {/* 입력 필드들 */}
      <button type="submit">글 작성하기</button>
    </form>
  );
}
```

### 🖱️ 버튼 클릭 이벤트

`PostItem.tsx`에서 삭제 버튼 클릭 처리:

```tsx
export default function PostItem({ post, onDelete }) {
  // 삭제 버튼 클릭 이벤트 처리
  const handleDelete = () => {
    // 사용자에게 비밀번호 입력 요청
    const password = window.prompt('비밀번호를 입력해주세요:');
    
    if (password !== null) {
      // 부모 컴포넌트의 삭제 함수 호출
      onDelete(post.id, password);
    }
  };

  return (
    <div>
      <p>{post.content}</p>
      <button onClick={handleDelete}>  {/* 클릭 이벤트 연결 */}
        삭제
      </button>
    </div>
  );
}
```

### 🔄 이벤트 처리 흐름

1. 사용자가 버튼을 클릭
2. `onClick={handleDelete}` 이벤트 핸들러 실행
3. `handleDelete` 함수가 실행됨
4. 필요한 처리(비밀번호 확인 등)를 수행
5. 부모 컴포넌트의 함수 호출

> 💡 **TypeScript 참고**: `React.FormEvent`는 폼 이벤트의 타입입니다. [TypeScript 참고 자료의 React와 TypeScript 섹션](TypeScript-Reference.md#react와-typescript)을 확인하세요!

---

## 6단계: 컴포넌트 간 소통하기

### 📞 부모-자식 컴포넌트 소통

React에서는 데이터가 위에서 아래로(부모→자식) 흐릅니다.

### 🏗️ 우리 프로젝트의 구조

```
Home (app/page.tsx)
├── PostForm ─── 글 작성 후 → Home에 알림
└── PostList
    └── PostItem ─── 삭제 버튼 클릭 → Home에 알림
```

### 📤 자식에서 부모로 데이터 전달

자식 컴포넌트에서 부모 컴포넌트로 데이터를 보내려면 **함수를 props로 전달**합니다:

```tsx
// app/page.tsx (부모)
export default function Home() {
  const [posts, setPosts] = useState([]);

  // 자식에게 전달할 함수들
  const handleAddPost = (content, password) => {
    // 새 게시글 추가 로직
    const newPost = { /* 새 게시글 데이터 */ };
    setPosts(prev => [newPost, ...prev]);
  };

  const handleDeletePost = (postId, password) => {
    // 게시글 삭제 로직
    setPosts(prev => prev.filter(p => p.id !== postId));
  };

  return (
    <div>
      {/* 자식 컴포넌트에 함수 전달 */}
      <PostForm onSubmit={handleAddPost} />
      <PostList posts={posts} onDelete={handleDeletePost} />
    </div>
  );
}
```

```tsx
// PostForm.tsx (자식)
export default function PostForm({ onSubmit }) {
  const handleSubmit = (e) => {
    // ... 입력값 검증
    
    // 부모의 함수 호출 - 데이터를 부모에게 전달
    onSubmit(content, password);
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* 폼 내용 */}
    </form>
  );
}
```

### 🔄 데이터 흐름 이해하기

1. **Home(부모)**이 `handleAddPost` 함수를 만듦
2. **PostForm(자식)**에게 이 함수를 `onSubmit` prop으로 전달
3. 사용자가 글을 작성하고 제출 버튼을 클릭
4. **PostForm**에서 `onSubmit(content, password)` 호출
5. **Home**의 `handleAddPost` 함수가 실행됨
6. **Home**의 `posts` 상태가 업데이트됨
7. 새로운 게시글이 목록에 표시됨

### 🎯 핵심 개념

- **Props Down**: 데이터는 위에서 아래로 전달
- **Events Up**: 이벤트는 아래에서 위로 전달
- **State Lifting**: 공통 상태는 부모 컴포넌트에서 관리

---

## 7단계: 스타일링 이해하기

### 🎨 Tailwind CSS란?

Tailwind CSS는 미리 만들어진 CSS 클래스를 조합해서 스타일을 만드는 방법입니다.

### 📏 기본 클래스들

```tsx
<div className="bg-white p-6 rounded-lg shadow-sm">
  {/* 
    bg-white: 흰색 배경
    p-6: 안쪽 여백 6단위
    rounded-lg: 둥근 모서리 (큰 크기)
    shadow-sm: 작은 그림자
  */}
</div>
```

### 🏗️ 우리 프로젝트의 스타일 예시

```tsx
// PostItem.tsx
<div className="bg-white border border-gray-200/50 rounded-2xl p-6 sm:p-8 lg:p-10 shadow-lg hover:shadow-xl transition-all duration-300">
  {/*
    bg-white: 흰색 배경
    border border-gray-200/50: 회색 테두리 (50% 투명도)
    rounded-2xl: 매우 둥근 모서리
    p-6 sm:p-8 lg:p-10: 화면 크기별 다른 여백
      - 기본: 6단위 여백
      - sm (640px+): 8단위 여백  
      - lg (1024px+): 10단위 여백
    shadow-lg: 큰 그림자
    hover:shadow-xl: 마우스 올릴 때 더 큰 그림자
    transition-all duration-300: 0.3초 부드러운 전환
  */}
</div>
```

### 📱 반응형 디자인

Tailwind에서는 화면 크기별로 다른 스타일을 적용할 수 있습니다:

```tsx
<h1 className="text-2xl sm:text-3xl lg:text-4xl">
  {/*
    text-2xl: 기본 크기 (모바일)
    sm:text-3xl: 640px 이상에서 더 큰 크기
    lg:text-4xl: 1024px 이상에서 가장 큰 크기
  */}
  단편
</h1>
```

### 🎯 색상과 그라데이션

```tsx
<button className="bg-gradient-to-r from-blue-500 to-purple-600 text-white">
  {/*
    bg-gradient-to-r: 왼쪽에서 오른쪽으로 그라데이션
    from-blue-500: 시작 색상 (파란색)
    to-purple-600: 끝 색상 (보라색)
    text-white: 흰색 글자
  */}
  버튼
</button>
```

### 🔧 CSS 변수 사용

`globals.css`에서 커스텀 애니메이션 정의:

```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fadeIn {
  animation: fadeIn 0.3s ease-out;
}
```

---

## 8단계: 프로젝트 전체 구조

### 🏗️ 전체 아키텍처 이해하기

```
app/page.tsx (메인 페이지)
│
├── 상태 관리
│   ├── posts: 게시글 목록
│   ├── handleAddPost: 게시글 추가 함수
│   ├── handleDeletePost: 게시글 삭제 함수
│   └── handleAddComment: 댓글 추가 함수
│
├── PostForm (글 작성 폼)
│   ├── content, password 상태
│   └── onSubmit → handleAddPost 호출
│
└── PostList (글 목록)
    └── PostItem (개별 글)
        ├── 댓글 목록 표시
        ├── 댓글 작성 폼
        ├── onDelete → handleDeletePost 호출
        └── onAddComment → handleAddComment 호출
```

### 📁 파일별 역할

#### `types.ts` - 데이터 구조 정의
```tsx
// 모든 컴포넌트에서 사용할 데이터 구조를 정의
export interface Post {
  id: string;
  content: string;
  password: string;
  createdAt: Date;
  comments: Comment[];
}

export interface Comment {
  id: string;
  nickname: string;
  content: string;
  password: string;
  createdAt: Date;
}
```

#### `app/layout.tsx` - 전체 페이지 틀
```tsx
// 모든 페이지에 공통으로 적용되는 레이아웃
export default function RootLayout({ children }) {
  return (
    <html lang="ko">
      <body className="bg-gradient-to-br from-slate-50 via-blue-50 to-indigo-100">
        <main className="w-full max-w-5xl bg-white/95 backdrop-blur-sm min-h-screen shadow-2xl">
          {children}  {/* 실제 페이지 내용이 여기에 들어감 */}
        </main>
      </body>
    </html>
  );
}
```

#### `app/page.tsx` - 메인 페이지 (데이터 관리 중심)
```tsx
// 전체 애플리케이션의 상태를 관리하는 최상위 컴포넌트
export default function Home() {
  // 모든 데이터를 여기서 관리
  const [posts, setPosts] = useState([]);
  
  // 모든 로직을 여기서 처리
  const handleAddPost = () => { /* 게시글 추가 */ };
  const handleDeletePost = () => { /* 게시글 삭제 */ };
  
  // 자식 컴포넌트들에게 데이터와 함수 전달
  return (
    <div>
      <PostForm onSubmit={handleAddPost} />
      <PostList posts={posts} onDelete={handleDeletePost} />
    </div>
  );
}
```

### 🔄 데이터 흐름 전체 그림

1. **초기 상태**: `Home`에서 가짜 데이터로 `posts` 상태 초기화
2. **화면 렌더링**: `PostList`와 `PostItem`들이 게시글 표시
3. **사용자 액션**: 글 작성 또는 삭제 버튼 클릭
4. **이벤트 전파**: 자식 컴포넌트에서 부모의 함수 호출
5. **상태 업데이트**: `Home`에서 `posts` 상태 변경
6. **재렌더링**: 변경된 데이터로 화면 다시 그리기

### 🎯 핵심 패턴

#### **단방향 데이터 흐름**
```
데이터: Home → PostList → PostItem ↓
이벤트: Home ← PostList ← PostItem ↑
```

#### **상태 끌어올리기 (State Lifting)**
- 여러 컴포넌트가 공유해야 하는 데이터는 공통 부모에서 관리
- 우리 프로젝트에서는 `Home`이 모든 게시글 데이터를 관리

#### **컴포넌트 분리**
- 각 컴포넌트는 하나의 역할만 담당
- `PostForm`: 글 작성만
- `PostList`: 목록 표시만  
- `PostItem`: 개별 글 표시만

---

## 🎓 학습 완료! 다음 단계

### ✅ 이제 할 수 있는 것들

1. **컴포넌트 만들기**: 재사용 가능한 UI 조각 생성
2. **Props 사용하기**: 컴포넌트 간 데이터 전달
3. **상태 관리하기**: useState로 동적 데이터 관리
4. **이벤트 처리하기**: 사용자 상호작용 처리
5. **스타일링하기**: Tailwind CSS로 예쁜 UI 만들기

### 🚀 더 학습하고 싶다면

1. **Next.js 공식 문서**: https://nextjs.org/docs
2. **React 공식 문서**: https://react.dev
3. **Tailwind CSS 문서**: https://tailwindcss.com/docs
4. **TypeScript 문서**: https://www.typescriptlang.org/docs

### 💡 실습 아이디어

우리 프로젝트를 확장해보세요:
1. 게시글 수정 기능 추가
2. 댓글 수정/삭제 기능 추가  
3. 게시글 검색 기능 추가
4. 좋아요 기능 추가
5. 이미지 업로드 기능 추가

### 🤝 도움이 필요할 때

- TypeScript 문법이 헷갈릴 때: [TypeScript 참고 자료](TypeScript-Reference.md) 확인
- 에러가 발생했을 때: 에러 메시지를 차근차근 읽어보기
- 새로운 기능을 추가하고 싶을 때: 기존 코드의 패턴을 따라하기

축하합니다! 이제 Next.js와 React의 기본을 이해하셨습니다! 🎉
