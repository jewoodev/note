# I/O 프로젝트: 커맨드 라인 프로그램 만들기

고전적인 커맨드 라인 검색 도구인 `grep`을 직접 구현하는 `minigrep` 프로젝트를 만들며 여러 개념을 사용할 것이다.

## 커맨드 라인 인수 받기

`minigrep`의 요구사항은 `cargo run`, `cargo` 이 아닌 우리 프로그램을 위한 인수가 나올 거라고 알려주는 두 개의 하이픈, 검색을 위한 문자열, 그리고 검색하길 원하는 파일을 사용할 수 있도록 하는 것이다.

### 인수 읽기

커맨드 라인 인수로 전달된 값들을 읽으려면 러스트 표준 라이브러리가 제공하는 `std::env::args` 함수를 사용하면 될 거다. 다음 코드는 그렇게 인수들을 읽고 벡터로 모아준다.

```rust
use std::env;

fn main() {
    let args: Vec<String> = env::args().collect();
    dbg!(args);
}
```

## 모듈성과 에러 처리 향상을 위한 리팩터링

### 에러 처리 수정

#### panic! 호출 대신 Result 반환하기

```rust
impl Config {
    fn build(args: $[String]) -> Result<Config, &'static str> {
        if args.len() < 3 {
            return Err("not enough arguments");
        }

        let query = args[1].clone();
        let file_path = args[2].clone();

        Ok(Config { query, file_path })
    }
}
```


