[← Errors as Values vs. Exceptions](../README.md) | [Next: Strategies in C# →](04-Strategies-in-CSharp.md)

# Go and Rust

Both languages deliberately left out exceptions for ordinary failures. Both keep a separate mechanism, called a **panic**, for bugs and situations with no way forward. They differ in how much the compiler enforces.

## Go: a convention

A Go function that can fail returns two things: a result and an `error`. An `error` of `nil` means success.

```go
var ErrOutOfRange = errors.New("port must be between 1 and 65535")

func parsePort(text string) (int, error) {
	port, err := strconv.Atoi(text)
	if err != nil {
		return 0, fmt.Errorf("parse port: %w", err)
	}
	if port < 1 || port > 65535 {
		return 0, ErrOutOfRange
	}
	return port, nil
}
```

The caller checks each step, and can add context on the way up:

```go
func parsePorts(http, admin string) (int, int, error) {
	httpPort, err := parsePort(http)
	if err != nil {
		return 0, 0, fmt.Errorf("http: %w", err)
	}
	adminPort, err := parsePort(admin)
	if err != nil {
		return 0, 0, fmt.Errorf("admin: %w", err)
	}
	return httpPort, adminPort, nil
}
```

`%w` **wraps** the original error: the new message contains the old error, and `errors.Is` can still find it.

```go
_, _, err := parsePorts("8080", "99999")
fmt.Println(err)                           // admin: port must be between 1 and 65535
fmt.Println(errors.Is(err, ErrOutOfRange)) // true
```

**Why Go chose this.** Its designers argued that `try`/`catch` makes code convoluted and encourages treating everyday failures, such as a file that won't open, as exceptional. The repeated `if err != nil` is a frequent complaint. In 2025, after several proposals failed to win broad support, the Go team said it would stop pursuing new error-handling syntax for the foreseeable future.

**The weak spot.** You always get both values, so nothing forces you to look at the error:

```go
port, _ := parsePort("abc") // error discarded, port is 0
```

## Rust: enforced by types

Rust returns `Result<T, E>`, which is *either* `Ok` holding a value *or* `Err` holding an error, never both. A type that is exactly one of several cases is called a **sum type** (Rust's keyword is `enum`).

```rust
#[derive(Debug)]
enum PortError {
    NotANumber(String),
    OutOfRange(u32),
}

fn parse_port(text: &str) -> Result<u32, PortError> {
    let port: u32 = text
        .parse()
        .map_err(|_| PortError::NotANumber(text.to_string()))?;
    if !(1..=65535).contains(&port) {
        return Err(PortError::OutOfRange(port));
    }
    Ok(port)
}
```

The `?` operator does the propagation: on `Ok` it unwraps the value, and on `Err` it returns the error from the current function. Go's `if err != nil` block becomes one character:

```rust
fn parse_ports(http: &str, admin: &str) -> Result<(u32, u32), PortError> {
    let http_port = parse_port(http)?;
    let admin_port = parse_port(admin)?;
    Ok((http_port, admin_port))
}
```

To reach the value, you have to deal with the possibility of an error. A `match` must cover every case, or the program doesn't compile:

```rust
match parse_ports("8080", "99999") {
    Ok((http, admin)) => println!("Listening on {http} and {admin}"),
    Err(PortError::NotANumber(text)) => println!("'{text}' is not a number"),
    Err(PortError::OutOfRange(port)) => println!("{port} is out of range"),
}
// 99999 is out of range
```

**Why Rust chose this.** It separates recoverable errors (`Result`) from unrecoverable ones (`panic!`), where many languages use exceptions for both.

**The escape hatch.** `.unwrap()` takes the value and panics if there is an error. It is handy in tests and prototypes, and risky elsewhere.

## Side by side

| | Go | Rust | C# exceptions |
| --- | --- | --- | --- |
| Failure shown in the signature | Yes | Yes | No |
| Shows *which* failures | No, just `error` | Yes, with a specific error type | No |
| Propagation | `if err != nil { return ... }` | `?` | Automatic |
| Forgetting to handle it | Allowed if you discard it | Compiler warning or error | Allowed, crashes if thrown |
| For bugs | `panic` | `panic!` | The same exceptions |

## Sources

- [Go FAQ: Why does Go not have exceptions?](https://go.dev/doc/faq#exceptions)
- [Go blog: Errors are values](https://go.dev/blog/errors-are-values)
- [Go blog: On | No syntactic support for error handling](https://go.dev/blog/error-syntax)
- [The Rust Programming Language: Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
