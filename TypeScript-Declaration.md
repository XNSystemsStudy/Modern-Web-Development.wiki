# 특징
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



