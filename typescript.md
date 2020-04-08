## Decorators

데코레이터를 사용하려면 커맨드 라인이나 tsconfig.json에서 experimentalDecorators 컴파일러 옵션을 사용하도록 활성화해야 한다.

#### 커맨드 라인
```
tsc --target ES5 –experimentalDecorators
```
#### tsconfig.json
```Json
{
    "compilerOptions": {
        "target": "ES5",
        "experimentalDecorators": true
    }
}
```

#### 참조(reference)
데코레이터는 @decorator과 같이 사용할 수 있으며 @[name]의 형식일 때 name에 해당하는 이름의 함수를 참조하게 된다.

#### 실행 시점(execute time)
이렇게 데코레이터로 정의된 함수는 데코레이터가 적용된 메소드가 실행되거나 클래스가 new라는 키워드를 통해 인스턴스화 될 때가 아닌 런타임 때 실행된다. 즉, 매번 실행되지 않는다.  

#### 데코레이터 팩토리
선언에 데코레이터를 적용하는 방법을 커스터마이징하고 싶다면 데코레이터 팩토리를 작성할 수 있다.
```javascript
function color(value: string) { // 이것은 데코레이터 팩토리입니다
    return function (target) { // 이것은 데코레이터입니다
        // 'target'과 'value'로 뭐든 해보세요...
    }
}

@color("value"); 
```
아래 메소드 데코레이더 참조

#### 데코레이터 구성
함수 f와 g을 구성할 때, 결과적인 합성 (f ∘ g)(x)은(는) f(g(x))와 동일하다.
```javascript
function f() {
    console.log("f(): evaluated");
    return function (target, propertyKey: string, descriptor: PropertyDescriptor) {
        console.log("f(): called");
    }
}

function g() {
    console.log("g(): evaluated");
    return function (target, propertyKey: string, descriptor: PropertyDescriptor) {
        console.log("g(): called");
    }
}

class C {
    @f()
    @g()
    method() {}
}

// f(): evaluated
// g(): evaluated
// g(): called
// f(): called
```
### 데코레이터 LIST

- 클래스 데코레이터 (Class Decorators)
- 메서드 데코레이터 (Method Decorators)
- 접근제어자 데코레이터 (Accessor Decorators)
- 프로퍼티 데코레이터 (Property Decorators)
- 매개변수 데코레이터 (Parameter Decorators)

### 클래스 데코레이터 (Class Decorators)
클래스 생성자에 적용 ( 새 생성자 함수를 반환하도록 선택해야하는 경우 원본 프로토타입을 유지 )

```javascript
function classDecorator<T extends {new(...args:any[]):{}}>(constructor:T) {
    return class extends constructor {
        newProperty = "new property";
        hello = "override";
    }
}

@classDecorator
class Greeter {
    property = "property";
    hello: string;
    constructor(m: string) {
        this.hello = m;
    }
}

console.log(new Greeter("world"));

// {"property":"property","hello":"override","newProperty":"new property"}
```

### 메서드 데코레이터 (Method Decorators)

```javascript
class Greeter {
    greeting: string;
    constructor(message: string) {
        this.greeting = message;
    }

    @enumerable(false)
    greet() {
        return "Hello, " + this.greeting;
    }
}

function enumerable(value: boolean) {
    return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        descriptor.enumerable = value;
    };
}
```
@enumerable(false) 데코레이터는 데코레이터 팩토리이다.   
@enumerable(false) 데코레이터가 호출되면 프로퍼티 Descriptor의 enumerable 프로퍼티를 수정한다.  

메서드 데코레이터의 표현식은 런타임에 다음 세 가지 인수와 함께 함수로 호출 된다.

- 정적 멤버에 대한 클래스의 생성자 함수거나 인스턴스 멤버에 대한 클래스의 프로토타입
- 멤버의 이름
- 멤버의 프로퍼티 Descriptor

### 접근제어자 데코레이터 (Accessor Decorators)

``` javascript
class Point {
    private _x: number;
    private _y: number;
    constructor(x: number, y: number) {
        this._x = x;
        this._y = y;
    }

    @configurable(false)
    get x() { return this._x; }

    @configurable(false)
    get y() { return this._y; }
}

function configurable(value: boolean) {
    return function (target: any, propertyKey: string, descriptor: PropertyDescriptor) {
        descriptor.configurable = value;
    };
}
```
 단일 멤버에 대한 접근제어자 get과 set 모두 데코레이팅하는 것을 허용하지 않는다. 대신 멤버의 모든 데코레이터가 순서를 따라 첫 번째 접근제어자에게 적용되어야 한다.  
 
접근제어자 데코레이터 표현식은 런타임시 다음 세 가지 인수와 함께 함수로 호출된다.

- 정적 멤버에 대한 클래스의 생성자 함수나 인스턴스 멤버에 대한 클래스의 프로토타입
- 멤버의 이름
- 멤버에 프로퍼티 Descriptor

### 프로퍼티 데코레이터 (Property Decorators)

``` javascript
class Greeter {
    @format("Hello, %s")
    greeting: string;

    constructor(message: string) {
        this.greeting = message;
    }
    greet() {
        let formatString = getFormat(this, "greeting");
        return formatString.replace("%s", this.greeting);
    }
}

import "reflect-metadata";

const formatMetadataKey = Symbol("format");

function format(formatString: string) {
    return Reflect.metadata(formatMetadataKey, formatString);
}

function getFormat(target: any, propertyKey: string) {
    return Reflect.getMetadata(formatMetadataKey, target, propertyKey);
}
```
@format("Hello, %s") 데코레이터는 데코레이터 팩토리.  
@format("Hello, %s")이 호출되면 reflect-metadata 라이브러리의 Reflect.metadata 함수를 사용하여 프로퍼티에 대한 메타 데이터 항목을 추가.  
getFormat를 호출하면 포맷에 대한 메타 데이터를 읽는다.  

프로퍼티 데코레이터는 특정 이름의 프로퍼티가 클래스에 대해 선언되는 것을 관찰하는 데만 사용할 수 있다.  

프로퍼티 데코레이터의 표현식은 런타임에 다음 두 가지 인수와 함께 함수로 호출 된다.

- 정적 멤버에 대한 클래스의 생성자 함수 또는 인스턴스 멤버에 대한 클래스의 프로토타입
- 멤버의 이름

### 매개변수 데코레이터 (Parameter Decorators)
``` javascript
class Greeter {
    greeting: string;

    constructor(message: string) {
        this.greeting = message;
    }

    @validate
    greet(@required name: string) {
        return "Hello " + name + ", " + this.greeting;
    }
}

import "reflect-metadata";

const requiredMetadataKey = Symbol("required");

function required(target: Object, propertyKey: string | symbol, parameterIndex: number) {
    let existingRequiredParameters: number[] = Reflect.getOwnMetadata(requiredMetadataKey, target, propertyKey) || [];
    existingRequiredParameters.push(parameterIndex);
    Reflect.defineMetadata(requiredMetadataKey, existingRequiredParameters, target, propertyKey);
}

function validate(target: any, propertyName: string, descriptor: TypedPropertyDescriptor<Function>) {
    let method = descriptor.value;
    descriptor.value = function () {
        let requiredParameters: number[] = Reflect.getOwnMetadata(requiredMetadataKey, target, propertyName);
        if (requiredParameters) {
            for (let parameterIndex of requiredParameters) {
                if (parameterIndex >= arguments.length || arguments[parameterIndex] === undefined) {
                    throw new Error("Missing required argument.");
                }
            }
        }

        return method.apply(this, arguments);
    }
}
```
@required 데코레이터는 필요에 따라 매개변수를 표시하는 메타 데이터 항목을 추가합니다.  
@validate 데코레이터는 기존 메서드을 호출하기 전에 기존의 greet 메서드를 validates 함수로 래핑합니다.  

매개변수 데코레이터는 매개변수가 메서드에 선언되었음을 관찰하는 데만 사용할 수 있다.  

매개변수 데코레이터의 표현식은 런타임에 다음 세 가지 인수와 함께 함수로 호출됩니다:

- 정적 멤버에 대한 클래스의 생성자 함수 또는 인스턴스 멤버에 대한 클래스의 프로토타입
- 멤버의 이름
- 함수의 매개 변수 목록내에 매개 변수의 서수(순서가 있는) 인덱스

### 메타 데이터
```
npm i reflect-metadata --save  
```

커맨드 라인
```
tsc --target ES5 --experimentalDecorators --emitDecoratorMetadata
```
tsconfig.json
```json
{
    "compilerOptions": {
        "target": "ES5",
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true
    }
}
```
TypeScript 컴파일러는 @Reflect.metadata 데코레이터를 사용하여 design-time 타입 정보를 주입
TypeScript는 데코레이터가 있는 선언에 대한 특정 타입의 메타 데이터를 방출하기 위한 지원을 포함하고 있다.  

``` javascript
import "reflect-metadata";

class Point {
    x: number;
    y: number;
}

class Line {
    private _p0: Point;
    private _p1: Point;

    @validate
    set p0(value: Point) { this._p0 = value; }
    get p0() { return this._p0; }

    @validate
    set p1(value: Point) { this._p1 = value; }
    get p1() { return this._p1; }
}

function validate<T>(target: any, propertyKey: string, descriptor: TypedPropertyDescriptor<T>) {
    let set = descriptor.set;
    descriptor.set = function (value: T) {
        let type = Reflect.getMetadata("design:type", target, propertyKey);
        if (!(value instanceof type)) {
            throw new TypeError("Invalid type.");
        }
        set(value);
    }
}

///////////////////////////////////////////////////////////////////////////////////////

class Line {
    private _p0: Point;
    private _p1: Point;

    @validate
    @Reflect.metadata("design:type", Point)
    set p0(value: Point) { this._p0 = value; }
    get p0() { return this._p0; }

    @validate
    @Reflect.metadata("design:type", Point)
    set p1(value: Point) { this._p1 = value; }
    get p1() { return this._p1; }
}
```


## Declare
타입스크립트 컴파일러에게 해당 변수가 어딘가에 선언되어 있따고 알려주는 행위로써 전역변수를 사용할 떄도 사용되고 .d.ts 파일을 만들때 사용 한다.

d.ts 파일은 말 그대로 구현되어져 있는 모듈에 대한 타입 선언 파일이다. 그러므로 모듈 구현과 타입 선언은 명백하게 분리해서 생각해야 한다. 모듈 구현 코드는 런타임에서 실제 돌아가는 동작부 코드이며, 타입 선언의 경우에는 컴파일되는 과정에서의 타입 검증을 위해 사용 된다.

#### 사용 이유
기존 javascript 모듈을 typescript 에서 사용하기 용이하도록 기존 javascript 모듈의 타입 정보를 별도의 파일로 선언  

#### 존재하는 .d.ts 파일 사용
```
npm install <module-name>
npm install @type/<module-name>
```
=> 타입 선언만 포함하는 모듈, 없는 경우 만들어 사용 가능

#### .d.ts 파일 위치
@

#### d.ts 작성법
- @types 안에 해당 모듈명의 디렉토리 생성
- 생성한 디렉토리 안에 index.d.ts생성
- export 할 타입의 인터페이스 선언
- 해당 인터페이스 타입의 변수 선언
- export 선언


### 커스텀 패키지 타이핑
1. tsconfig.json 파일에서 compilerOptions의 typeRoots 설정
```javascript
{
  "compilerOptions": {
    "noImplicitAny": true,
    "noImplicitThis": true,
    "noImplicitReturns": true,
    "strict": true,
    "typeRoots": ["./types"], // 보통 types 폴더를 만들어 타입 정의
    "declaration": true, // lib 만들 때 .d.ts 파일을 자동으로
    "declarationDir": "./types" // 이 폴더에 만들어주는 옵션
  }
}
```
2. 엠비언트 모듈 types/example-lib.d.ts 에서 타이핑
```javascript
declare module 'example-lib' { // 이 부분 'example-lib'
  const exampleLib: boolean;
  export default exampleLib;
}
```

3. example1.ts에서 불러오기
```javascript
import example from 'example-lib'; // 불러오는 'example-lib'이 일치해야함. 파일 이름이 중요한 것은 아님.
```
### 전역
1. 전역 객체 window 커스텀 타이핑
```javascript
window.hello = 'a'
const error = new Error('');
error.code;
```

이 코드를 TypeScript에서 사용하려고 할 때는, 타입에러가 발생한다. 해결을 위해서는 다음과 같이 한다.  

2. types/example-global.d.ts 파일 작성
```javascript
export {} // global 객체를 확장하려는 경우, ambient 또는 external module을 사용해야 하는데,
// ambient module을 사용할 수 없으므로,
// export {} 를 통해 external module로 만들어줌
declare global {
  interface Window {
    hello: string;
  }
  interface Error {
    code?: any;
  }
}
```