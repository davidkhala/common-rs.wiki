# native test
```
#[cfg(test)]
mod tests {
// other package used only for testing
    use super::*;

    #[test]
    fn test_case() {
        assert_eq!("100", "100");
    }
}

```

run by `cargo test`
