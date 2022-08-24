Welcome to the cpp wiki!

[OOP 특징]

1. Polymorphism
  - overriding : 이름은 동일하지만 내용은 다른 함수를 호출 가능한 특징
    (virtual 함수가 선언된 클래스는 virtual table을 만들어 해당 객체 주소의 첫번재 offset에 위치시킴)
   
     * static binding: 컴파일 타임에 어떤 함수가 호출될지 결정
          * 참조하는 객체의 타입보다 포인터 타입에 따라 멤버함수를 호출
            > Parent *p = new Child() : p는 parent의 멤버함수 호출 
           
     * dynamic binding : 런타임에 어떤 함수가 호출될지 결정

  - reference: https://marmelo12.tistory.com/m/285

2. Inheritance (composition 과 비교)
  - Inheritance : 기존에 정의되어 있는 클래스의 필드와 메소드를 물려받아 새로운 클래스를 생성하는 기법
         - 중복 코드 제거(코드 재사용성)와 기능 확장을 쉽게 할 수 있음
         - 클래스들간 계층적 구조를 만들 수 있음
         - 그러나, 하위 클래스가 상위 클래스 구현에 의존하므로 상위 클래스 변경에 취약함
  - composition
         - 이때, 추가하고 싶은 클래스의 인스턴스를 새로운 클래스의 private 필드로 참조하여 인스턴스의 메소드를 호출하는 방식으로 구현 가능
         
3. Abstraction

4. Encaptulation
   - 데이터, 인터페이스, 클래스 등 구현 가능한 모든 것에 대한 은닉 (가변성에 대한 은닉) 
   - private으로 변수 선언하여 외부로부터 데이터 hiding 하고,
     getter/setter 메소드 통해 간접 접근 (setter: 데이터 할당 전 유효성 검사 가능/ getter만 구현할 시 read-only)

5. RTTI
  - 상위(부모) 클래스로 casting 가능하다는 기능을 이용하여 (dynamic cast),
    

***

Q. Enum class 사용 목적 (기존 enum 과 비교)
   1) 전방 선언 가능 - 메모리 할당(underlying type 명시 없으면,int 크기로 할당 / 명시 없이 int 보다 큰 값 지정시 컴파일 에러) 
   2) enumerator 의 이름 scope을 enum class 로 한정 (댜른 enum 클래스에서 동일한 이름 사용 가능)
   3) 정수형으로 암시적 변환 되지 않음 (정수형 변수처럼 사용시 컴파일 에러) - static_cast 해서 사용

Q. inheritance 와 composition 차이
   1) inheritance -> is-a, composition -> has-a 관계

***
