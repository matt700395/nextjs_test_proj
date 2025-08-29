# TypeScript 문법 참고 자료

> 이 문서는 Next.js 학습 중 필요할 때 참고하는 TypeScript 문법 가이드입니다.

## 📖 목차
1. [기본 타입](#기본-타입)
2. [인터페이스 (Interface)](#인터페이스-interface)
3. [함수 타입](#함수-타입)
4. [배열과 객체](#배열과-객체)
5. [제네릭](#제네릭)
6. [유틸리티 타입](#유틸리티-타입)
7. [React와 TypeScript](#react와-typescript)

---

## 기본 타입

### 문자열, 숫자, 불린
```typescript
const message: string = "안녕하세요";
const age: number = 25;
const isActive: boolean = true;
```

### 배열
```typescript
const numbers: number[] = [1, 2, 3];
const names: string[] = ["김철수", "이영희"];
```

---

## 인터페이스 (Interface)

### 객체의 구조를 정의
```typescript
// 사용자 정보 구조 정의
interface User {
  id: string;
  name: string;
  age: number;
  email?: string; // ? = 선택적 속성 (있어도 되고 없어도 됨)
}

// 사용 예시
const user: User = {
  id: "1",
  name: "김철수",
  age: 30
  // email은 선택사항이므로 생략 가능
};
```

### 프로젝트에서 사용된 예시
```typescript
// 게시글 구조
interface Post {
  id: string;
  content: string;
  password: string;
  createdAt: Date;
  comments: Comment[];
}

// 댓글 구조
interface Comment {
  id: string;
  nickname: string;
  content: string;
  password: string;
  createdAt: Date;
}
```

---

## 함수 타입

### 기본 함수 타입
```typescript
// 매개변수와 리턴 타입 지정
function add(a: number, b: number): number {
  return a + b;
}

// 화살표 함수
const multiply = (a: number, b: number): number => {
  return a * b;
};
```

### 프로젝트에서 사용된 예시
```typescript
// 게시글 삭제 함수
const handleDeletePost = (postId: string, password: string) => {
  // 함수 내용...
};

// 댓글 추가 함수
const handleAddComment = (postId: string, comment: Omit<Comment, 'id' | 'createdAt'>) => {
  // 함수 내용...
};
```

---

## 배열과 객체

### 배열 메서드와 타입
```typescript
const posts: Post[] = []; // Post 타입의 배열

// 배열에 새 항목 추가
setPosts(prevPosts => [newPost, ...prevPosts]);

// 배열에서 특정 항목 찾기
const post = posts.find(p => p.id === postId);

// 배열에서 특정 항목 제거
setPosts(prevPosts => prevPosts.filter(p => p.id !== postId));
```

---

## 제네릭

### 기본 개념
```typescript
// T는 타입 변수 (어떤 타입이든 될 수 있음)
function identity<T>(arg: T): T {
  return arg;
}

// 사용
const result = identity<string>("hello"); // string 타입
const number = identity<number>(42);      // number 타입
```

### React useState와 제네릭
```typescript
// useState에 타입 지정
const [posts, setPosts] = useState<Post[]>([]);
const [name, setName] = useState<string>('');
const [count, setCount] = useState<number>(0);
```

---

## 유틸리티 타입

### Omit (특정 속성 제외)
```typescript
// Comment에서 'id'와 'createdAt'을 제외한 타입
type NewComment = Omit<Comment, 'id' | 'createdAt'>;

// 실제 사용 예시
const newComment: NewComment = {
  nickname: "사용자",
  content: "댓글 내용",
  password: "1234"
  // id와 createdAt은 제외됨
};
```

### Partial (모든 속성을 선택적으로)
```typescript
// User의 모든 속성이 선택적이 됨
type PartialUser = Partial<User>;
```

---

## React와 TypeScript

### 컴포넌트 Props 타입
```typescript
// Props 인터페이스 정의
interface PostItemProps {
  post: Post;
  onDelete: (postId: string, password: string) => void;
}

// 컴포넌트에서 사용
export default function PostItem({ post, onDelete }: PostItemProps) {
  // 컴포넌트 내용...
}
```

### 이벤트 타입
```typescript
// 폼 제출 이벤트
const handleSubmit = (e: React.FormEvent) => {
  e.preventDefault();
  // 폼 처리...
};

// 입력 변경 이벤트
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setValue(e.target.value);
};
```

### useState 타입
```typescript
// 문자열 상태
const [message, setMessage] = useState<string>('');

// 불린 상태
const [isLoading, setIsLoading] = useState<boolean>(false);

// 객체 배열 상태
const [users, setUsers] = useState<User[]>([]);
```

---

## 💡 학습 팁

1. **타입 추론 활용**: TypeScript는 값을 보고 타입을 자동으로 추론하므로, 명시적으로 타입을 지정하지 않아도 되는 경우가 많습니다.

2. **에러 메시지 읽기**: TypeScript 에러 메시지는 매우 친절합니다. 에러가 발생하면 메시지를 차근차근 읽어보세요.

3. **점진적 적용**: JavaScript 코드에서 시작해서 점진적으로 타입을 추가해나가는 것이 좋습니다.

4. **공식 문서**: [TypeScript 공식 문서](https://www.typescriptlang.org/docs/)를 참고하세요.

---

## 🔗 Next.js 학습과 연계

이 참고 자료는 Next.js 학습 중 다음과 같은 상황에서 참고하세요:

- **컴포넌트 작성 시**: Props 타입과 이벤트 타입 참고
- **상태 관리 시**: useState와 제네릭 참고
- **데이터 구조 설계 시**: 인터페이스와 유틸리티 타입 참고
- **함수 작성 시**: 함수 타입과 매개변수 타입 참고

Next.js 학습자료로 돌아가서 실습하며 필요할 때마다 이 문서를 참고하세요! 📚
