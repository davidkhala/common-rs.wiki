# crate: the rust package
A crate is the smallest amount of code that the Rust compiler considers at a time.
- Crates can contain modules, and the modules may be defined in other files that get compiled with this crate

Crate naming allowed RegEx: `^[a-zA-Z_-]+[a-zA-Z0-9_-]*$`
- block list: `@`, `/` 

## binary crate 
Binary crates are programs you can compile to an executable that you can run(e.g. a command-line program or a server)
- `fn main(){}` is required

## library crate
- the default: Most of the time when Rustaceans say “crate”, they mean library crate

# Cargo: the package manager

# mod 模块

## 文件分层
https://rustwiki.org/zh-CN/rust-by-example/mod/split.html
```
// 此声明将会查找名为 `my.rs` 或 `my/mod.rs` 的文件，并将该文件的内容放到此作用域中一个名为 `my` 的模块里面。
mod my;

fn main() {
    my::function();
   
}

```

