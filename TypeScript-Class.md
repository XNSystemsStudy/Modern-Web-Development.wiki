# 클래스

## 인스턴스 vs. 클래스 타입
```typescript
class Shape {
    constructor() { }
}

let instance1:Shape = new Shape();
let class1:typeof Shape = Shape;

```