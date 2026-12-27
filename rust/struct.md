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
    username: String::from("jewoo"),
    password: String::from("1004"),
};
```

필드의 이름과 해당 필드에 저장할 값을 키:값 쌍의 형태로 추가해야 한다. 필드 순서는 정의했을 때와 일치하지 않아도 된다.

구조체 내 특정 값은 점 표기법으로 얻어올 수 있으며 가변 인스턴스라면 같은 방식으로 특정 필드의 값을 변경할 수 있다. 가변성은 해당 인스턴스 전체가 지니게 된다. 일부 필드만 가변으로 만들 수 없다.

필드명과 거기에 저장할 값이 담긴 변수명이 같으면 한 번만 적어도 된다.

## 업데이트 문법

```rust
let user2 = User {
    username: String::from("yunho"),
    ..user1
};
```

몇 개의 필드의 값만 바꾸고 싶다면 위와 같은 업데이트 문법을 사용할 수 있다. `..user1`은 제일 끝에 적어야 하지만, 다른 필드들은 순서가 상관없다.

이 예제에서 `user1.active`는 `bool`이라 복사되고, `user1.password`는 `String`이라 소유권이 `user2`로 이동한다. 따라서 `user1` 전체를 다시 사용할 수는 없지만, 이동하지 않은 `user1.username`은 여전히 사용할 수 있다.

## 함수와 메서드의 차이

러스트에서 **메서드는 함수의 한 종류다.** 사용자가 활성 상태인지 확인하는 코드를 자유 함수와 메서드로 각각 작성해 보자.

### 자유 함수 (Free Function)

특정 타입에 소속되지 않고 독립적으로 정의한 함수를 자유 함수라고 한다.

```rust
fn is_active(user: &User) -> bool {
    user.active
}
```

`is_active(&user)`처럼 호출한다. 매개변수로 `User`의 참조를 받더라도 함수 자체는 `User` 타입에 속하지 않는다.

### 연관 함수 (Associated Function)

특정 타입과 연관된 함수를 연관 함수라고 한다. `impl User` 블록 안에 정의한 함수는 모두 `User`의 연관 함수다.

```rust
impl User {
    fn new(username: String, password: String) -> Self {
        Self {
            active: true,
            username,
            password,
        }
    }
}
```

여기서 `Self`는 `impl`의 대상인 `User` 타입을 가리킨다. `new`는 인스턴스를 만들 때 관례적으로 붙이는 이름이다. 러스트에서 생성자 역할을 하는 특별한 키워드는 아니다.

```rust
let mut user = User::new(String::from("jewoo"), String::from("1004"));
```

`new`처럼 `self`를 받지 않는 연관 함수는 자바의 정적 메서드처럼 인스턴스 없이 타입 이름으로 호출할 수 있다.

### 메서드 (Method)

**연관 함수 중 첫 번째 매개변수로 `self`를 받는 함수를 메서드라고 한다.** 앞서 작성한 `is_active`를 `User`의 메서드로 옮기면 다음과 같다.

```rust
impl User {
    fn is_active(&self) -> bool {
        self.active
    }
}
```

자바의 인스턴스 메서드에서는 호출 대상인 `this`가 암묵적으로 전달된다. 러스트에서는 메서드를 정의할 때 호출 대상을 `self`로 명시한다. 여기서 `&self`는 `self: &Self`의 축약형이므로 앞서 자유 함수가 받던 `user: &User`와 같은 타입이다.

| 구분 | 정의 예시 | 호출 예시 |
|---|---|---|
| 자유 함수 | `fn is_active(user: &User)` | `is_active(&user)` |
| `self`를 받지 않는 연관 함수 | `impl User` 안의 `fn new(...)` | `User::new(...)` |
| 메서드 | `impl User` 안의 `fn is_active(&self)` | `user.is_active()` |

### 메서드도 함수처럼 호출할 수 있다

다음 두 표현식은 같은 메서드를 호출한다.

```rust
user.is_active();
User::is_active(&user);
```

점 표기법으로 메서드를 호출하면 러스트는 필요에 따라 호출 대상을 자동으로 역참조하거나 빌린다. 위 예제에서는 `is_active`가 `&self`를 받으므로 러스트가 `user`를 불변으로 빌려 전달한다.

따라서 `User::new(...)`와 `User::is_active(&user)`처럼 둘 다 `::`로 호출하더라도, 정의에서 첫 번째 매개변수로 `self`를 받는 `is_active`만 메서드다.

### 메서드에서 소유권과 가변성 표현하기

`self`를 어떻게 선언하는지 보면 메서드가 호출 대상을 어떻게 사용하는지 알 수 있다.

| 매개변수 | 의미 |
|---|---|
| `self` | 값을 소유권과 함께 전달받는다. |
| `&self` | 값을 불변으로 빌린다. |
| `&mut self` | 값을 가변으로 빌린다. |

`is_active`는 필드를 읽기만 하므로 `&self`로 충분하다. 반면 사용자 이름과 비밀번호를 변경하는 `change`는 필드에 새 값을 대입해야 하므로 `&mut self`를 사용한다.

```rust
impl User {
    fn change(&mut self, username: String, password: String) -> Result<(), &'static str> {
        if !self.is_active() {
            return Err("비활성 사용자의 정보는 변경할 수 없습니다.");
        }

        self.username = username;
        self.password = password;
        Ok(())
    }
}
```

```rust
let result = user.change(String::from("yunho"), String::from("1234"));
assert_eq!(result, Ok(()));
assert_eq!(user.username, "yunho");
```

앞서 `let mut user`로 선언한 이유는 `change`를 호출할 때 `user`를 가변으로 빌려야 하기 때문이다. 호출이 끝나면 빌림도 끝나므로 같은 `user`에서 변경된 이름을 확인할 수 있다.
