# 구조체

자바의 클래스와 비슷한 개념이다. 

```rust
struct User {
    active: bool,
    username: String,
    password: String,
}
```

인스턴스 생성 방법은 다음과 같다.

```rust
let user1 = User {
    active: true,
    username: jewoo,
    password: 1004,
}
```

필드의 이름과 해당 필드에 저장할 값을 키:값 쌍의 형태로 추가해야 한다. 필드 순서는 정의했을 때와 일치하지 않아도 된다.

구조체 내 특정 값은 점 표기법으로 얻어올 수 있으며 가변 인스턴스라면 같은 방식으로 특정 필드의 값을 변경할 수 있다. 가변성은 해당 인스턴스 전체가 지니게 된다. 일부 필드만 가변으로 만들 수 없다.

필드명과 거기에 저장할 값이 담긴 변수명이 같으면 한 번만 적어도 된다.

## 업데이트 문법

```rust
let user2 = User {
    email: String::from("yunho@example.com"),
    ..user1
};
```

몇 개의 필드의 값만 바꾸고 싶다면 위와 같은 업데이트 문법을 사용할 수 있다. `..user1`은 제일 끝에 적어야 하지만, 다른 필드들은 순서가 상관없다.

이 문법은 대입과 마찬가지로 `=`을 이용한다는 점에 주목하자. 따라서 `user2`를 생성한 후에는 `user1`을 사용할 수 없어질 수 있는데, 필드가 이동하기 때문이다.

## 메서드 문법

기존에 있던 `User` 매개변수를 갖던 메서드는 구조체에 정의된 메서드로 바꿀 수 있다.

```rust
impl User {
    fn change(&self, username: String, password: String) -> Result {
        if (!active) return Err("Can not change deactive user.")
        &self.username = username;
        &self.password = password;
    }
}
```

`User`의 콘텍스트에 함수를 정의하기 위해서 `User`에 대한 `impl` 블록을 만들어야 한다. 이 블록 내의 모든 것은 `User` 타입과 연관된다. 

`change` 시그니처에서 `user: &User` 대신 `&self`를 사용했다. `&self`는 실제로는 `self: &Self`를 줄인 것이다. `impl` 블록 내에서 `Self`는 `impl` 블록의 대상이 되는 타입의 별칭이다. 메서드는 `Self` 타입의 `self` 라는 이름의 매개변수를 첫 번째 매개변수로 가져야 하는데, 그렇게 해야 매개변수 자리에 적어놓은 `self` 형태의 축약형을 쓸 수 있다. 

메서드가 `Self`의 인스턴스를 빌려온다는 것을 나타내기 위해 `self` 축약형 앞에 `&`를 계속 붙여둘 필요가 있음에 주목하자. 메서드는 다른 매개변수가 그런 것처럼 `self`의 소유권을 가져올 수도, 지금처럼 `self`를 불변으로 빌려올 수도, 가변으로 빌려올 수도 있다.

함수 대신 메서드를 사용하는 주된 이유는 메서드 구문을 제공하고 모든 메서드 시그니처 내에 `self` 타입을 반복할 필요가 없다는 것 외에도 코드를 더 조직적으로 만들기 위한 이유가 있다. `User`의 기능과 관련된 코드를 라이브러리 곳곳에서 찾아내는 것보다, 하나의 `impl` 블록 내에 이 타입의 인스턴스로 할 수 있는 모든 것들을 찾아내는 구조가 조직적인 측면에서 더 좋기 때문이다.

