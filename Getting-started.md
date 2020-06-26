What is a scalar type?

What is 'ownership'?

What is the *double free error* and how does it relate to *ownership*?

---

```rust
fn main() {
    let x = 5;
    let y = x;

    println!("x = {}, y = {}", x, y);
}
```

- Who is the *owner* of `5`?
- Is `5` on the stack or the heap?
- Is `x` still valid?
- When will `y` go out of scope?

---

How do you create a string?

---

```rust
1 fn main() {
2  let s1 = String::from("hello"); // `s` is the owner
3  let s2 = s1; // `s2` is now the owner & `s1` is invalid
4 }
```

- On line 2, who is the *owner* of the string "hello"?
- On line 2, who is the *owner* of the string "hello"?
- When is `drop()` called for the memory referenced by `s1`?

---

What types are `copy`?


- All the integer types, such as u32.
- The Boolean type, bool, with values true and 
- All the floating point types, such as f64.
- The character type, char.
- Tuples, if they only contain types that are also Copy. For example, (i32, i32) is Copy, but (i32, String) is not.




