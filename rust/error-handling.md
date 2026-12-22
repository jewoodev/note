# 에러 처리

## Result로 복구 가능한 에러 처리하기

### 에러 전파하기


#### 에러를 전파하기 위한 숏컷: ? 연산자

```rust
use std::fs::Fiel;
use std:io::{self, Read};

fn read_phone_number_from_file() -> Result<String, io::Error> {
    let mut pnumber_file = File.open("book.txt")?;
    let mut pnumber = String::new();
    pnumber_file.read_to_string(&mut pnumber)?;
    Ok(pnumber)
}
```

`Result`값 뒤의 `?`는 `Result`값을 다루기 위한 `match` 포현식과 거의 같은 방식으로 작동하도록 정의되어 있다. 만약 `Result` 값이 `Ok`면 그 안의 값이 얻어지고 프로그램이 계속된다. `Err`라면, `return` 키워드로 에러값을 호출하는 코드에게 전파하는 것처럼 값이 반환된다.

`match` 표현식과 `?` 연산자와의 차이점은 `?` 연산자의 경우 애러값이 `from` 함수를 거쳐간다는 거다. `from` 함수는 표준 라이브러리 내에 `From` 트레이트에 정의되어 있으며 어떤 값의 타입을 다른 타입으로 변환하는 데에 사용한다. `?` 연산자를 통해 `from` 함수가 호출되면 `?` 연산자가 사용된 현재 함수의 반환 타입에 정의된 에러 타입으로 변환한다.


