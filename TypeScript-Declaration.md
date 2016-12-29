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

## 프로토콜(인터페이스), 메소드
Objectvice-C와 swift에서 사용하는 protocol에 해당한다. 자바에서는 인터페이스라고 부른다. TypeScript에서의 interface는 광범위하게 사용하기 때문에 문맥에 따른 의미를 명확하게 구분해야 한다.

프로토콜로 사용하는 interface는 클래스의 인스턴스 요소만 기술해야 한다.

아래의 코드에서 Triangle은 implements를 통한 Drawable을 구현하지는 않았지만 duck typing의 적용되어 Drawable을 따른다고 판단한다.

```typescript
interface Drawable {
    width: number;
    height: number;
    draw(): void;
}

interface Rotatable {
    angle: number;
    rotate(angle: number): void;
}

class Circle implements Drawable, Rotatable {
    width: number;
    height: number;
    angle: number;
    constructor(width: number, height: number) {
        this.width = width;
        this.height = height;
        this.angle = 0;
    }
    draw() {}
    rotate(angle: number) {}
}

class Retangle implements Drawable {
    width: number;
    height: number;
    constructor(width: number, height: number) {
        this.width = width;
        this.height = height;
    }
    draw() {}
}

class Triangle {
    width: number;
    height: number;
    constructor(width: number, height: number) {
        this.width = width;
        this.height = height;
    }
    draw() {}
}

let circle = new Circle(100, 100);
let rect = new Retangle(200, 200);
let tri = new Triangle(300, 300);

let shapes: Drawable[] = [circle, rect, tri];
```

## constructor
Constructor는 인스턴스 요소가 아닌 클래스의 정적인 요소가 된다. 프로토콜을 기술할 때 함께 사용할 수 없다. 

```typescript
interface ShapeConstructor {
    new (width: number, height: number): Drawable;
}

function shapeFactory(ctor: ShapeConstructor, width: number, height: number) {
    return new ctor(width, height);
}

let circle = shapeFactory(Circle, 100, 100);
let rect = shapeFactory(Retangle, 200, 200);
```

## 함수이면서 오브젝트
자바스크립트만의 독특한 특징 중 하나가 함수는 오브젝트라는 것이다. 기존의 라이브러리는 이런 패턴을 많이 사용하고 있다. 이런 경우에는 다음과 같이 표현할 수 있다.

```typescript
interface Counter {
    (start: number): string;
    start: number;
    current: number;
    interval: number;
    inc(): void;
    reset(): void;
    show(): void;
}

function getCounter(): Counter {
    let counter: Counter = <Counter>function (start: number) { 
        counter.start = start;
        counter.current = start;
    };
    counter.interval = 10;
    counter.reset = function () { 
        counter.current = counter.start; 
    };
    counter.inc = function () { 
        counter.current += counter.interval; 
    };
    counter.show = function() {
        console.log(`current = ${counter.current}`);
    }
    return counter;
}

let c1 = getCounter();
let c2 = getCounter();
c1(10);
c2(1000);
c1.show();
c2.show();

c1.inc();
c2.inc();
c1.show();
c2.show();
```
