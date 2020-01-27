## 호출 스택 (Call Stack)  
### 자바스크립트 엔진  
가장 대중적인 자바스크립트의 엔진은 구글의 V8 엔진이다. V8 엔진은 크롬과 노드 안에서 동작한다.  
자바스크립트 엔진은 다음과 같은 두 가지 주요 구성 요소로 이루어져 있다. 

#### 메모리 힙(Memory Heap)  
객체는 힙, 대부분 구조화되지 않은 메모리 영역에 할당된다. 변수와 객체에 대한 모든 메모리 할당은 여기서 발생한다.  
 

#### 호출 스택(Call Stack)
자바스크립트는 단일 스레드 프로그래밍 언어이므로, 단일 호출 스택이 있다. 단일 호출 스택이 있다는 뜻은 한 번에 하나의 일(Task)만 처리할 수 있다는 뜻이다.

```javascript  
function multiply(x, y) {
    return x * y;
}
function printSquare(x) {
    var s = multiply(x, x);
    console.log(s);
}
printSquare(5);
```

#### 예외 처리 시 스택의 동작  
```javascript  
function foo() {
    throw new Error('SessionStack will help you resolve crashes :)');
}
function bar() {
    foo();
}
function start() {
    bar();
}
start();
```
#### 스택 오버플로우  
```javascript  
function foo() {
    foo();
}
foo();
```

## Value Types and Reference Types  

#### Primitives (copied by value)  
- null  
- undefined  
- Number  
- String  
- Boolean  

변수들을 다른 변수에 “=”이라는 키워드를 이용하여 할당할 때, 새로운 변수에 값을 복사(Copy) 하게 된다. ( 값에 의해 복사 )

```javascript  
var a = 5;
var b = a;
a = 10;
console.log(a); // 10
console.log(b); // 5
// this is also true for string, boolean, null, undefined
```

#### Objects (copied by reference)  
- Object  
- Array  
- Function  

값(non-primitive value)이 할당된 변수들은 그 값으로 향하는 참조(reference) 를 갖게 된다. 참조(reference) 는 메모리에서의 객체의 위치를 가리키고 있으며, 변수는 실제로 값을 가지고 있지 않다.  
  
객체와 같은 참조 타입의 값이 “=”와 같은 키워드를 이용하여 다른 변수로 복사될 때, 그 값의 주소는 실제로 복사된다. ( 객체는 값 대신 참조로 복사된다.)  

```javascript  
var a = [];
var b = a;
a.push(1);
console.log(a); // [1]
console.log(b); // [1]
console.log(a === b); // true
```

## == vs === vs typeof

JavaScript는 엄격한 비교 및 형변환 비교 두가지를 갖고 있다. 

#### 동등 연산자 (==)  
동등 연산자는 만약 피연산자들이 서로 다르면 같은 타입으로 바꾼다, 그다음 strict 비교를 적용한다. 만약 두 피연산자 둘 다 객체라면, 자바스크립트가 메모리의 같은 객체를 참조 할 때 내부 내용을 비교하며, 두 피연자가 메모리의 같은 객체를 가리킨다면 두 객체를 같다고 한다.   
  
```javascript 
Syntax
x == y
Examples
  1   ==  1        // true
 "1"  ==  1        // true
  1   == '1'       // true
  0   == false     // true
  0   == null      // false

  0   == undefined // false
null  == undefined // true
```

#### 일치 연산자(Identity / strict equality) (===)  
일치 연산자는 피연산자들이 타입 변환 없이 strictly equal일 때를 말한다.  
  
```javascript
yntax
x === y
Examples
3 === 3   // true
3 === '3' // false
```

#### typeof  
typeof는 unary 오퍼레이터이다. unary 오퍼레이터로는 ! 라던가 - 등과 같이 인자를 하나만 받을 수 있는 연산자를 뜻한다. 즉, 함수가 아니고 연산자이기 때문에 괄호를 사용하면 안 된다.  
  
해당 변수의 primitive(기본)타입을 반환해준다.
- undefined  
- boolean  
- string  
- number  
- object  
- function  

```javascript  
typeof 3; // === 'number' 
typeof 'str'; // === 'string' 
typeof {}; // === 'object' 
typeof []; // === 'object' 
typeof function () {}; // === 'function' 

typeof null; // === 'object'
```  

null은 ‘falsy’한 유일한 원시 값임과 동시에 ‘object’인 특별한 존재이기 때문에 생각한 결과가 안나올 수 있다. 따라서 객체를 비교하기 위해서는 비슷한 instanceof를 사용한다.  

## instanceof   
instanceof 는 비교 연산자로 >,<,== 와 같이 두개의 인자를 받는 연산자로 앞의 비교 연산자들을 이용하는 기분으로 사용하면 된다. 하지만 결과로 리턴하는 것은 typeof와는 성질이 조금 다르다. instanceof는 해당하는 변수가 사용하고 있는 prototype의 chain을 2번째 인자와 쭉 비교해서 true/false 값을 리턴 한다.  

```javascript
var Person = function(){ 
	this.name = "unikys"; 
}; 
var inst = new Person(); 
inst instanceof Person; // === true 
inst instanceof Object; // === true 
typeof inst; // === 'object'
```   

## Expression vs Statement  
자바스크립트에는 대표적인 2가지 문법적 카테고리가 있다.  

- Statements (문장)  
- Expressions (표현식)  

표현식(Expression)은 문장(Statement)처럼 동작할 수 있기 때문에 이 둘을 구분하는 것은 중요하다. 그리고 이것은 표현문(Expression statement)이 존재하는 이유이나 반대로 봤을 때 문장(Statement)은 표현식(Expression)처럼 동작할 수 없다.

#### 표현식(Expressions)  
표현식은 값을 만들어낸다.  

```javascript
2 + 2 * 3 / 2

(Math.random() * (100-20)) + 20

functionCall()
window.history ? useHistory() : noHistoryFallback()
1+1, 2+2, 3+3
declaredVariable
true && functionCall()
true && declaredVariable
```

표현식은 반드시 상태(State)를 바꿀 필요는 없다.  

```javascript  
const assignedVariable = 2; // 이건 문장(Statement)입니다. assignedVariable은 상태입니다.
assignedVariable * 4 // 표현식(Expression)입니다.
assignedVariable * 10 // 표현식(Expression)입니다.
assignedVariable - 10 // 표현식(Expression)입니다.
```

#### 문장(Statements)  

자바스크립트의 문장(Statement)은 다음과 같습니다  

- if  
- if-else  
- while  
- do-while  
- for  
- switch  
- for-in  
- with (deprecated)  
- debugger  
- variable declaration  

#### 함수 선언, 함수 표현식 그리고 네임드(Named) 함수 표현식  

함수 선언은 문장(Statement)이다.  
```javascript  
function foo (func) {
  return func.name;  
}
```  
함수 표현식은 표현식이다. 바로 우리가 익명 함수라 부르는 것들이다.  
```javascript  
console.log(foo(function () {} )); // ""
```  
네임드 함수 표현식은 표현식이다. 익명 함수처럼요. 하지만 이 함수는 이름이 붙었다.  
```javascript  
console.log(foo(function myName () {} )); // "myName"
```  

#### 표현식을 문장으로 바꾸기: 표현식 문장(Expression Statements)  
```javascript  
2+2 // 그 자체로는 표현식입니다.

foo(2+2) // 어디든 값이 들어가야 할 곳에서 사용할 수 있다.

true ? 2+2 : 1 + 1

function foo () {return 2+2}

2+2; // 표현식 문장(Expression Statements)
foo(2+2;) // 문법 에러(Syntax Error)
```  

####  세미콜론 vs 콤마 연산자  
세미콜론을 붙이면, 여러 줄의 문장(Statements)을 하나의 줄에 넣을 수 있습니다.

```javascript  
const a; function foo () {}; const b = 2;
콤마 연산자는 우리가 여러 개의 표현식을 연결할 수 있도록 도와줍니다. 반환은 마지막 표현식만 반환합니다.

console.log( (1+2, 3, 4) ) // 4

console.log( (2, 9/3, function () {}) ) //function () {}

console.log( (3, true ? 2+2 : 1+1) ) // 4
```  

## Message Queue and Event Loop  
자바스크립트는 기본적으로 단일쓰레드에서 동작한다. 하지만 주로 웹에 쓰이는 언어다보니, 단일쓰레드에서 동기적으로만 동작한다면 이런저런 문제가 발생할 수 있다. 이러한 문제상황에 대비해서, 자바스크립트에서는 단일쓰레드에서도 비동기적인 프로그래밍이 가능하도록 몇가지 장치를 해두었는데, 그것이 Event Queue와 Event Loop이다.  

 일반적으로 자바스크립트에서 "콜백 함수"로 실행된 함수들은 실행과 함께 별도의 WebApi로 보내져서 동작한다.  
그리고 동작이 끝나면 Event Loop는 EventQueue에 에 있는 함수들을 차례로 실행시킨다.  

#### Mdn에서는 Event Queue에 대한 동작을 위와 같이 정의하고 있다.

```javascript  
 while(queue.waitForMessage()){
  queue.processNextMessage();
}
```  
이 때, queue.waitForMessage() 함수는 현재 아무 메시지도 없다면 새로운 메시지 도착을 동기적으로 기다린다.  
  
만약, 대기열에 메세지가 없는데 새로운 메세지가 들어왔다면, 곧바로 해당 메세지가 실행된다.  
하지만 기존에 다른 메세지가 기존에 존재한다면, 먼저 있던 메세지들의 동작이 다 끝나야 다음 메세지가 동작할 수 있다.  
```javascript  
setTimeout(funcA, 0);
```   
이것만 보면 마치 0초 뒤에 바로 함수가 실행되어야 할 것 같지만 그렇지 않다. 다음 두 가지 이유 때문이다.  

- 콜스택에 이미 다른 함수가 쌓여있다.  
- Event Queue에 먼저 온 메세지가 쌓여있다.  

다음 두 가지 경우에 자바스크립트는 쌓여있는 콜스택을 최우선으로 처리하고, 이후 먼저 온 메세지를 처리한다.  


## JavaScript Engines  
자바스크립트 엔진은 자바스크립트 코드를 실행하는 프로그램 혹은 인터프리터를 말한다. 자바스크립트 엔진은 표준적인 인터프리터로 구현될 수도 있고 혹은 자바스크립트 코드를 바이트코드로 컴파일하는 저스트인타임(just-in-time) 컴파일로러 구현할 수도 있다.  
  
아래는 자바스크립트 엔진을 구현하는 유명한 프로젝트들이다.  

- V8: 오픈소스, 구글에서 개발, C++로 작성됨
- Rhino: 모질라파운데이션에서 관리, 오픈소스, 전체가 자바로 개발됨
- SpiderMonkey : 최초의 자바스크립트 엔진. 예전에는 넷스케이프 네비게이터에 사용됐고 지금은 파이어폭스에 사용됨
- JavaScriptCore: 오픈소스, 니트로라는 이름으로도 알려져 있으며 애플이 사파리를 위해 개발함
- KJS: KDE의 엔진으로서 KDE프로젝트의 컨커러 웹 브라우저를 위해 해리 포텐이 개발함
- Chakra (JScript9): 인터넷익스플로러
- Chakra (JavaScript): 마이크로소프트엣지
- Nashorn: 오픈JDK의 일환으로 오픈소스이며 오라클 자바언어와 툴그롭으로 작성됨
- JerryScript: 사물인터넷을 위한 경량 엔진

#### 자바스크립트 엔진 파이프라인  

##### <7> 자바스크립트 엔진들이 소스 코드를 기계어로 만들기까지 공통적으로 수행하는 과정  

자신이 작성한 자바스크립트 소스 코드에서부터 시작한다.
자바스크립트 엔진은 소스 코드를 파싱해서 Abstract Syntax Tree(AST) 로 만든다. 그리고 AST를 바탕으로, 인터프리터는 바이트 코드를 생성한다. 여기까지가 자바스크립트로 작성된 코드를 실제로 엔진이 실행하는 부분이다.
코드를 더 빠르게 실행하기 위해, 바이트코드는 프로파일링 된 데이터와 함께 최적화 컴파일러(optimizing compiler)로 보내진다. 이곳에서는 프로파일링 데이터를 기반으로 매우 최적화 된 기계어를 생성한다. 만약 정확하지 않은 결과가 나왔다면 다시 deoptimizes하여 바이트 코드로 되돌린다.

#### 각 엔진의 차이점  
엔진에 따라 더 많은 최적화 컴파일러를 갖고 있다. 인터프리터는 바이트코드를 빠르게 생성할 수 있지만 효율적인 코드가 아니다. 반대로 최적화 컴파일러는 시간이 조금 더 걸리지만 훨씬 효율적인 기계 코드를 생성한다. 따라서 , 어떤 엔진은 여러 개의 최적화 컴파일러를 선택함으로써 복잡해지는 비용을 감수하고 이러한 인터프리터와 컴파일러 사이의 균형을 필요에 따라 세부적으로 제어할 수 있도록 한 것이다.  

## DOM and Layout Trees  
문서 객체 모델(The Document Object Model, 이하 DOM) 은 HTML, XML 문서의 프로그래밍 interface 이다. DOM은 문서의 구조화된 표현(structured representation)을 제공하며 프로그래밍 언어가 DOM 구조에 접근할 수 있는 방법을 제공하여 그들이 문서 구조, 스타일, 내용 등을 변경할 수 있게 돕는다. DOM 은 구조화된 nodes와 property 와 method 를 갖고 있는 objects로 문서를 표현한다. 이들은 웹 페이지를 스크립트 또는 프로그래밍 언어들에서 사용될 수 있게 연결시켜주는 역할을 담당한다.  

DOM 은 프로그래밍 언어는 아니지만 DOM 이 없다면 자바스크립트 언어는 웹 페이지 또는 XML 페이지 및 요소들과 관련된 모델이나 개념들에 대한 정보를 갖지 못하게 된다. 문서의 모든 element - 전체 문서, 헤드, 문서 안의 table, table header, table cell 안의 text - 는 문서를 위한 document object model 의 한 부분이다. 때문에, 이러한 요소들을 DOM 과 자바스크립트와 같은 스크립팅 언어를 통해 접근하고 조작할 수 있는 것이다.   
  
https://longkiss77.blog.me/221656493478  

## this, call, apply and bind  

### this  
this는 일반적으로 메소드를 호출한 객체가 저장되어 있는 속성입니다.  
```javascript  
function MyClass () {
    this.property1 = "value1";
}

MyClass.prototype.method1 = function() {
    console.log(this.property1);
}

var my1 = new MyClass();
my1.method1();
```  
메소드를 호출한 객체는 my1이 되며 method1은 메소드가 된다. method1()이 실행되면 메소드 내부에는 자바스크립트 엔진에 의해 this 속성이 생기게 된다. this에는 mthod1을 호출한 my1 객체가 저장된다.  
  
this가 만들어지는 경우,  
- 일반 함수에서 this -> window
- 중첩 함수에서 this -> window
- 이벤트에서 this -> 이벤트 객체
- 메소드에서 this -> 메소드 객체
- 메소드 내부의 중첩 함수에서 this -> window

#### 일반 함수에서 this -> window 

```javascript  
var data = 10;        // 1
function outer() {
    this.data = 20;   // 2
    data = 30;        // 3

    console.log("1. data = " + data);
    console.log("2. this.data = " + this.data);
    console.log("3. window.data = " + window.data);
}
outer();   // 1. data = 30 , 2. this.data = 30 , 3. window.data = 30
```   
data 모두 전역 변수인 data를 나타낸다.  

#### 중첩 함수에서 this -> window  
```javascript 
var data = 10;            // 1
function outer() {
    function inner() {
        this.data = 20;   // 2
        data = 30;        // 3

        console.log("1. data = " + data);
        console.log("2. this.data = " + this.data);
        console.log("3. window.data = " + window.data);
    }
    inner();
}
outer();  // 1. data = 30 , 2. this.data = 30 , 3. window.data = 30
```  
data 모두 전역 변수인 data를 나타낸다.  

####  이벤트에서 this -> 이벤트 객체
```javascript 
var data = 10;             // 1
$("#myButton").click(function () {
    this.data = 20;    // 2
    data = 30;         // 3

    console.log("1. data = " + data);
    console.log("2. this.data = " + this.data);
    console.log("3. window.data = " + window.data);
});  // 1. data = 30 , 2. this.data = 20 , 3. window.data = 30
```  
2의 data는 #myButton 객체의 data, 3번 data는 전역 변수인 data를 나타낸다.  

####  메소드에서 this -> 메소드 객체  

```javascript  
var data = 10;              // 1
function MyClass () {
    this.data = 0;
}
MyClass.prototype.method1 = function () {
    this.data = 20;         // 2
    data = 30;              // 3

    console.log("1. data = " + data);
    console.log("2. this.data = " + this.data);
    console.log("3. window.data = " + window.data);
}

var my1 = new MyClass();
my1.method1();  // 1. data = 30 , 2. this.data = 20 , 3. window.data = 30
```  
2의 data는 my1 객체의 data, 3번 data는 전역 변수인 data를 나타낸다. (1의 data)  

#### 메소드 내부의 중첩 함수에서 this -> window  

```javascript  
var data = 10;             // 1
function MyClass () {
    this.data = 0;
}
MyClass.prototype.method1 = function () {
    function inner() {
        this.data = 20;         // 2
        data = 30;              // 3

        console.log("1. data = " + data);
        console.log("2. this.data = " + this.data);
        console.log("3. window.data = " + window.data);
    }
    inner();
}

var my1 = new MyClass();
my1.method1(); // 1. data = 30 , 2. this.data = 30 , 3. window.data = 30
```  
data 모두 전역 변수인 data를 나타낸다.  

### call  
call 메서드는 모든 함수에서 사용할 수 있으며, this를 특정 값으로 지정할 수 있다.  

```javascript  
 <script type="text/javascript">
    const bruce = {
        name : 'Bruce'
    };

    const madeline = {
        name : 'Madeline'
    };

    //이 함수는 어떤 객체에도 연결되지 않았지만 this를 사용함.
    function greet(){
        return `Hello, I'm ${this.name}`;
    };

    greet();               // 'Hello, I'm undefined' - this는 어디에도 묶이지 않음
    greet.call(bruce)     // 'Hello, I'm Bruce'     - this는 bruce
    greet.call(madeline)   // 'Hello, I'm Madeline'  - this는 madeline
</script>
```
함수를 호출하면서 call을 사용하고 this로 사용할 객체를 넘기면 해당 함수가 주어진 객체의 메서드인 것처럼 사용할 수 있다. call의 첫 번째 매개변수는 this로 사용할 값이고, 매개변수가 더 있으면 그 매개변수는 호출하는 함수로 전달된다.  
  
### apply  
apply는 함수 매개변수를 처리하는 방법을 제외하면 call과 완전히 같다. call은 일반적인 함수와 마찬가지로 매개변수를 직접 받지만, apply는 매개변수를 배열로 받는다.  
  
```javascript  
<script type="text/javascript">
    const arr = [2,3,-5,15,7];

    Math.min.apply(null, arr); // -5
    Math.max.apply(null, arr); // 15
    // null은 현재 객체로 사용될 객체 , 선택 사항 
</script>
```  
 apply는 배열 요소를 함수 매개변수로 사용해야 할 때 유용하다. apply를 설명할 때 흔히 사용하는 예제는 배열의 최소값과 최대값을 구하는 것이다. 자바스크립트의 내장 함수인 Math.min 과 Math.max 는 매개변수를 받아 그중 최소값과 최대값을 각각 반환한다. apply를 사용하면 기존 배열을 이들 함수에 바로 넘길 수 있다.  
  
### bind  
this의 값을 바꿀 수 있는 마지막 함수는 bind이다. bind를 사용하면 함수의 this 값을 영구히 바꿀 수 있다. update 메서드를 이리저리 옮기면서 호출할 때 this 값은 항상 bruce가 되게끔, call이나 apply, 다른 bind와 함께 호출하더라도 this 값이 bruce가 되도록 하려면 bind를 사용한다.  
  
```javascript
<script type="text/javascript">
    const updateBruce = update.bind(bruce);

    updateBruce(1904, "actor");
    // bruce 는 이제 { name: "Bruce", birthYear: 1904, occupation: "actor" }

    updateBruce.call(madeline, 1274, "king");
    // bruce 는 이제 { name: "Bruce", birthYear: 1274, occupation: "king" };
    // madeline은 변하지 않음
</script>
```  
  
## Prototype Inheritance and Prototype Chain

### 프로토타입 객체
클래스 기반 객체지향 프로그래밍 언어는 객체 생성 이전에 클래스를 정의하고 이를 통해 객체(인스턴스)를 생성한다. 하지만 프로토타입 기반 객체지향 프로그래밍 언어는 클래스 없이(Class-less)도 (ECMAScript 6에서 클래스가 추가되었다) 객체를 생성할 수 있다  
  
자바스크립트의 모든 객체는 자신의 부모 역할을 담당하는 객체와 연결되어 있다. 그리고 이것은 마치 객체 지향의 상속 개념과 같이 부모 객체의 프로퍼티 또는 메소드를 상속받아 사용할 수 있게 한다. 이러한 부모 객체를 Prototype(프로토타입) 객체 또는 줄여서 Prototype(프로토타입)이라 한다.  
  
Prototype 객체는 생성자 함수에 의해 생성된 각각의 객체에 공유 프로퍼티를 제공하기 위해 사용한다.  
  
객체를 생성할 때 프로토타입은 결정된다. 결정된 프로토타입 객체는 다른 임의의 객체로 변경할 수 있다. 이것은 부모 객체인 프로토타입을 동적으로 변경할 수 있다는 것을 의미한다. 이러한 특징을 활용하여 객체의 상속을 구현할 수 있다.   
  
### Prototype Chain   
자바스크립트는 특정 객체의 프로퍼티나 메소드에 접근하려고 할 때 해당 객체에 접근하려는 프로퍼티 또는 메소드가 없다면 [[Prototype]]이 가리키는 링크를 따라 자신의 부모 역할을 하는 프로토타입 객체의 프로퍼티나 메소드를 차례대로 검색한다. 이것을 프로토타입 체인이라 한다.  
  
```javascript
var student = {
  name: 'Lee',
  score: 90
}
console.dir(student);
console.log(student.hasOwnProperty('name')); // true
console.log(student.__proto__ === Object.prototype); // true
console.log(Object.prototype.hasOwnProperty('hasOwnProperty')); // true
```  
student 객체는 hasOwnProperty 메소드를 가지고 있지 않으므로 에러가 발생하여야 하나 정상적으로 결과가 출력되었다. 이는 student 객체의 [[Prototype]]이 가리키는 링크를 따라가서 student 객체의 부모 역할을 하는 프로토타입 객체(Object.prototype)의 메소드 hasOwnProperty를 호출하였기 때문에 가능한 것이다.  

```javascript
var person = {
  name: 'Lee',
  gender: 'male',
  sayHello: function(){
    console.log('Hi! my name is ' + this.name);
  }
};

console.dir(person);

console.log(person.__proto__ === Object.prototype);   // ① true
console.log(Object.prototype.constructor === Object); // ② true
console.log(Object.__proto__ === Function.prototype); // ③ true
console.log(Function.prototype.__proto__ === Object.prototype); // ④ true
```

 https://poiemaweb.com/js-prototype  

 
### Prototype Inheritance

#### Object.create를 이용하여 상속

```javascript
function SuperClass (name) {
  this.name = name;
}
SuperClass.prototype.say = function () {
  console.log(`I am ${this.name}`);
}

function SubClass (name) {
  SuperClass.call(this, name);
}
SubClass.prototype = Object.create(SuperClass.prototype);
SubClass.prototype.constructor = SubClass;
SubClass.prototype.run = function () {
  console.log(`${this.name} is running`);
}

const evan = new SubClass('Evan');
``` 
 - evan -> SubClass.prototype -> SuperClass.prototype으로 이어지는 프로토타입 체인
  
  https://evan-moon.github.io/2019/10/27/inheritance-with-prototype/  
  https://developer.mozilla.org/ko/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain  \
  
```javascripit
function Animal () {
    this.name = "없어요"
}
Animal.prototype.getName = function () {
    console.log(this.name);
}

function Dog () { }
Dog.prototype = new Animal();

var myDog = new Dog();
console.dir(myDog);
```
https://beomy.tistory.com/3  

## map, reduce, filter  
### map
#### arr.map((currentValue, index , array) => { return 요소 });  
  
##### map의 기본 원리  
반복문을 돌며 배열 안의 요소들을 1대1로 짝지어 주는 것  
map을 실행하는 배열과 결과로 나오는 배열이 다른 객체  
  
```javascript
const oneTwoThree = [1, 2, 3];
let result = oneTwoThree.map((v) => {
  console.log(v);
  return v;
});
// 콘솔에는 1, 2, 3이 찍힘
oneTwoThree; // [1, 2, 3]
result; // [1, 2, 3]
oneTwoThree === result; // false
```
  
### reduce   
#### arr.reduce((accumulator, currentValue, currentIndex, array) => { return 결과 }, 초깃값);  
  
reduce()는 빈 요소를 제외하고 배열 내에 존재하는 각 요소에 대해 callback 함수를 한 번씩 실행하는데, 콜백 함수는 다음의 네 인수를 받습니다.  

- accumulator
- currentValue
- currentIndex
- array
  
```javascript
const numberList = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
 
const initValue = 0;
 
const totalResult = numberList.reduce((initialValue, currentValue, currentIndex, array) => {
    return initialValue + currentValue;
}, initValue);  // 55

const fruit = ['apple', 'grape', 'banana', 'apple', 'orange', 'grape', 'apple', 'orange'];
 
const result = fruit.reduce((object, currentValue) => {
    if (!object[currentValue]) {
        object[currentValue] = 0;
    }
    object[currentValue]++;
 
    return object;
}, {});
 
console.debug(result);  // apple : 3 , banana :　１，　grape :　2 , orange : 2　
```
  
###  filter()  
#### arr.filter(callback(element[, index[, array]])[, thisArg])  
  
filter()는 배열 내 각 요소에 대해 한 번 제공된 callback 함수를 호출해, callback이 true로 강제하는 값을 반환하는 모든 값이 있는 새로운 배열을 생성한다.  

```javascript
var arr = [4, 15, 377, 395, 400, 1024, 3000]
var arr2 = arr.filter((v) => (v % 5 === 0))
console.log(arr2)    // [15, 395, 400, 3000]
```

### 클로저란?
MDN에서는 클로저를 다음과 같이 정의하고 있다.  
클로저는 독립적인 (자유) 변수를 가리키는 함수이다. 또는, 클로저 안에 정의된 함수는 만들어진 환경을 ‘기억한다’.  

흔히 함수 내에서 함수를 정의하고 사용하면 클로저라고 한다. 하지만 대개는 정의한 함수를 리턴하고 사용은 바깥에서 하게된다.  
```javascript
let a = "1";
function outer() {
    let b = "2"
    return function() {
        let c = "3";
        console.log(a, b, c);
    }
};

let inner = outer();
console.log(inner());
```
```javascript
// 에러가 날 것 같은 상황
// let inner = outer();
// inner 변수를 풀어보면
let inner = function() { 
    let c = "3";
    console.log(a, b, c);
}
console.log(inner());
// Uncaught ReferenceError: a is not defined...
```
```javascript
function hello(name) {
  var _name = name;
  return function() {
    console.log('Hello, ' + _name);
  };
}

var hello1 = hello('승민');
var hello2 = hello('현섭');
var hello3 = hello('유근');

hello1(); // 'Hello, 승민'
hello2(); // 'Hello, 현섭'
hello3(); // 'Hello, 유근'

// 여기서 메모리를 release 시키기 클로저의 참조를 제거해야 한다.
hello1 = null;
hello2 = null;
hello3 = null;

```
#### 반복문 클로저
```javascript
var i;
for (i = 0; i < 10; i++) {
  setTimeout(function() {
    console.log(i);
  }, 100);
}

var i;
for (i = 0; i < 10; i++) {
  (function(j) {
    setTimeout(function() {
      console.log(j);
    }, 100);
  })(i);
}
```
https://hyunseob.github.io/2016/08/30/javascript-closure/  
https://velog.io/@ki_blank/Javascript-%ED%81%B4%EB%A1%9C%EC%A0%80Closure  

--- 
### 재귀(Recursion)
함수는 함수 안에서 자기 자신을 다시 호출하는 것을 재귀함수라고 한다.

```javascript
function factorial(x) {
  if (x<0) return;   // 종료 조건
  if (x===0) return 1; // 기반 조건 
  return x * factorial(x-1); // 재귀
}

factorial(3);
// 6
```
#### 재귀의 3가지 중요한 특성
- 종료 조건 - 좋지 않은 입력 값이 들어왔을 때, 재귀가 계속하여 동작하는 것을 방지
- 기반 조건(Base case, 기저 상태) - 재귀 함수를 멈춘다는 점을 감안하면, 기반 조건은 어쩌면 재귀의 종료조건과 비슷
			       기반 조건은 재귀 함수의 목적     
- 재귀 - 함수가 자기 자신을 호출

```javascript
var sports = { 
	soccer : {step: {value : 11}, time: 90}, 
	basketball : {member: 5, time: 48} 
};

 function showValues(sports) {
	 var type, obj; 
	 for(type in sports) {
		 obj = sports[type];
		 typeof obj === "object" ? showValues(obj) : console.log(type + " : " + obj); 
	}
 }

 showValues(sports); 
/*
 * 실행 결과 *
 value : 11
 time : 90 
 member : 5
 time: 48 
*/
```
### Promise
프로미스는 자바스크립트 비동기 처리에 사용되는 객체입니다. 여기서 자바스크립트의 비동기 처리란 ‘특정 코드의 실행이 완료될 때까지 기다리지 않고 다음 코드를 먼저 수행하는 자바스크립트의 특성’을 의미합니다.

#### 프로미스의 3가지 상태(states)
- Pending(대기) : 비동기 처리 로직이 아직 완료되지 않은 상태
```javascript
new Promise(function (resolve, reject) {
  // ...
});
new Promise() // 메서드를 호출하면 Pending(대기) 상태
```
- Fulfilled(이행) : 비동기 처리가 완료되어 프로미스가 결과 값을 반환해준 상태
```javascript
function getData() {
  return new Promise(function (resolve, reject) {
    var data = 100;
    resolve(data);
  });
}

// resolve()의 결과 값 data를 resolvedData로 받음
getData().then(function (resolvedData) {
  console.log(resolvedData); // 100
});
```
then()을 이용하여 처리 결과 값을 받을 수 있습니다.

- Rejected(실패) : 비동기 처리가 실패하거나 오류가 발생한 상태
```javascript
 function getData() {
  return new Promise(function (resolve, reject) {
    reject(new Error("Request is failed"));
  });
}

// reject()의 결과 값 Error를 err에 받음
getData().then().catch(function (err) {
  console.log(err); // Error: Request is failed
});
```
실패한 이유(실패 처리의 결과 값)를 catch()로 받을 수 있습니다.



#### 여러 개의 프로미스 연결하기 (Promise Chaining)
```javascript
new Promise(function(resolve, reject){
  setTimeout(function() {
    resolve(1);
  }, 2000);
})
.then(function(result) {
  console.log(result); // 1
  return result + 10;
})
.then(function(result) {
  console.log(result); // 11
  return result + 20;
})
.then(function(result) {
  console.log(result); // 31
});

 
function getData() {
  return new Promise(function (resolve, reject) {
    reject('failed');
  });
}
```
#### 프로미스의 에러 처리 방법
```javascript
// 1. then()으로 에러를 처리하는 코드
// then()의 두 번째 인자로는 감지하지 못하는 오류
function getData() {
  return new Promise(function (resolve, reject) {
    resolve('hi');
  });
}

getData().then(function (result) {
  console.log(result);
  throw new Error("Error in then()"); // Uncaught (in promise) Error: Error in then()
}, function (err) {
  console.log('then error : ', err);
});


// 2. catch()로 에러를 처리하는 코드
// catch()로 오류를 감지하는 코드
function getData() {
  return new Promise(function (resolve, reject) {
    resolve('hi');
  });
}

getData().then(function (result) {
  console.log(result); // hi
  throw new Error("Error in then()");
}).catch(function (err) {
  console.log('then error : ', err); // then error :  Error: Error in then()
});
```
따라서, 더 많은 예외 처리 상황을 위해 프로미스의 끝에 가급적 catch()를 사용하는 것이 좋다.

https://joshua1988.github.io/web-development/javascript/promise-for-beginners/
--
### 자료 구조

자료 구조는 데이터를 특정 방식으로 구성하고 저장함으로써 더 효율적으로 접근하고 수정할 수 있게 해줍니다. 간단히 말해, 자료 구조는 데이터 값들, 데이터 간의 관계, 그리고 데이터를 다룰 수 있는 함수와 작업의 모임입니다.  

- 연결 리스트 - 연결 리스트는 각 데이터들을 포인터로 연결하여 관리하는 자료구조이다.  
![](https://github.com/lcb707/doc/blob/master/image/linked_list.PNG)  
- 이중 연결 리스트 - 단순 연결 리스트는 특정 노드의 왼쪽 노드를 알 방법이 없다 이를 보완해서 양쪽 방향을 가지는 연결 리스트를 이중 연결 리스트라고 한다  
![](https://github.com/lcb707/doc/blob/master/image/linked_list2.PNG)  
- 큐 - 큐는 한쪽 방향으로 데이터가 삽입되고 반대 방향으로 데이터가 삭제되는 구조이다.
![](https://github.com/lcb707/doc/blob/master/image/queue.PNG)  
- 스택 - 스택은 모든 요소들의 삽입과 삭제가 리스트의 한쪽 끝에서만 수행되는 제한 조건을 가지는 선형 자료 구조 이다.
![](https://github.com/lcb707/doc/blob/master/image/stack.PNG)  
- 해시 테이블 - 해시테이블은 key와 value로 데이터를 저장하는 자료구조 중 하나이다.   
![](https://github.com/lcb707/doc/blob/master/image/hash.PNG)  
- 트리 - 트리는 노드로 이루어진 자료 구조
![](https://github.com/lcb707/doc/blob/master/image/tree.PNG)  
- 힙 - 완전 이진 트리의 일종으로 우선순위 큐를 위하여 만들어진 자료구조이다.  
최대 힙  
![](https://github.com/lcb707/doc/blob/master/image/max_hip.PNG)  
최소 힙  
![](https://github.com/lcb707/doc/blob/master/image/min_hip.PNG)  
- 우선순위 큐 - 큐에서 우선 순위를 갖는 요소부터 빠져나오는 구조  

- 트라이 -   문자열에서의 검색을 빠르게 해주는 자료구조
![](https://github.com/lcb707/doc/blob/master/image/trie.PNG)


### 알고리즘
알고리즘은 어떤 종류의 문제를 풀 수 있는 정확한 방법이며, 일련의 작업을 정확하게 정의해 놓은 규칙들입니다.  
























 

