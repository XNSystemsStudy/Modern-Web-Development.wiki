# 선언
직접 타입스크립트로 작성을 한 경우에는 별도의 선언이 불필요한 경우가 대부분이다. C 언어처럼 별도의 헤더 파일이 필요하지 않기 때문이다. 
그렇지만 이미 존재하는 자바스크립트에 대해서는 선언 파일(*.d.ts)를 만들어야 한다. 이 경우에는 한 가지로 표현할 수 있는 것이 아니기 때문에 전체 구조 및 구현의 의도를 파악하여 적합한 형태로 표현하는 것이 중요하다. 
## 함수
interface를 이용하거나

```typescript
interface SumFunc {
        (a:number, b:number): number;
}
```

type을 이용할 수 있다.

```typescript
type SumFunc = (a:number, b:number) => number;
```

아래와 같이 사용한다.

```typescript
var fn: SumFunc = function(a, b) {
        return a + b;
}
```

## 배열
```typescript
interface NameList {
    [index: number]: string;
}
```

```typescript
type NameList = Array<string>;
```

```typescript
let users:NameList = ['kim', 'lee', 'park'];
```



