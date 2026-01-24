# 🦀 Rust Guessing Game - Key Concepts Glossary

A beginner-friendly reference guide for understanding Rust concepts in the guessing game tutorial.

---

## 📦 Project & Package Management

### **Cargo**
- **What:** Rust's build system and package manager
- **Does:** Compiles code, manages dependencies, runs tests
- **Commands:**
  - `cargo new <name>` - Creates new project
  - `cargo build` - Compiles your code
  - `cargo run` - Compiles and runs your code
  - `cargo update` - Updates dependencies
  - `cargo doc --open` - Opens documentation

### **Crate**
- **What:** A collection of Rust source code files
- **Types:**
  - **Binary crate:** Executable program (your guessing game)
  - **Library crate:** Code meant to be used by other programs (like `rand`)
- **Example:** `rand` is a library crate for random numbers

### **Cargo.toml**
- **What:** Configuration file for your project
- **Contains:** Project metadata and dependencies
- **Example:**
  ```toml
  [package]
  name = "guessing_game"
  version = "0.1.0"
  edition = "2024"
  
  [dependencies]
  rand = "0.8.5"  # External dependency
  ```

### **Cargo.lock**
- **What:** Auto-generated file that locks dependency versions
- **Why:** Ensures reproducible builds
- **Don't:** Manually edit this file

---

## 📥 Importing & Using Code

### **`use` Statement**
- **What:** Brings items into scope so you can use them
- **Syntax:** `use path::to::item;`
- **Examples:**
  ```rust
  use std::io;              // Brings io module
  use std::cmp::Ordering;   // Brings Ordering enum
  use rand::Rng;            // Brings Rng trait
  ```

### **`::` (Double Colon)**
- **What:** Path separator, like `/` in file paths
- **Uses:**
  - Access items in modules: `std::io`
  - Call associated functions: `String::new()`
  - Access enum variants: `Ordering::Less`

### **Prelude**
- **What:** Items automatically imported into every Rust program
- **Examples:** `println!`, `Option`, `Result`, `String`
- **Why:** Common items you need in almost every program

---

## 🔤 Variables & Data

### **`let` Statement**
- **What:** Creates a variable
- **Default:** Variables are **immutable** (can't change)
- **Examples:**
  ```rust
  let apples = 5;           // Immutable - can't change
  let mut bananas = 5;      // Mutable - can change
  ```

### **`mut` (Mutable)**
- **What:** Keyword that makes a variable changeable
- **Why needed:** Rust variables are immutable by default for safety
- **Example:**
  ```rust
  let mut guess = String::new();
  // We can now modify 'guess'
  ```

### **Shadowing**
- **What:** Creating a new variable with the same name as an old one
- **Why:** Reuse variable names when converting types
- **Example:**
  ```rust
  let guess = String::new();     // guess is a String
  let guess: u32 = guess.parse(); // guess is now a number
  // This creates a NEW variable, doesn't change the old one
  ```

### **Type Annotation**
- **What:** Explicitly telling Rust what type a variable is
- **Syntax:** `let variable: Type = value;`
- **Example:**
  ```rust
  let guess: u32 = "42".parse().expect("Not a number!");
  //        ^^^^ This tells Rust we want a u32
  ```

---

## 📊 Data Types

### **String**
- **What:** Growable, UTF-8 text stored on the heap
- **Create:** `String::new()` - Makes empty string
- **Use:** Storing user input, text that can grow

### **&str (String Slice)**
- **What:** View into string data, fixed size
- **Example:** `"Hello"` is a &str
- **Use:** String literals, read-only text

### **u32 (Unsigned 32-bit Integer)**
- **What:** Whole number from 0 to 4,294,967,295
- **Why u32:** Good for small positive numbers
- **Other number types:**
  - `i32` - Signed 32-bit (-2 billion to +2 billion)
  - `i64` - Signed 64-bit (bigger range)
  - `u64` - Unsigned 64-bit (bigger positive range)

---

## 🎯 Functions & Methods

### **Function**
- **What:** Reusable block of code
- **Syntax:**
  ```rust
  fn function_name(parameter: Type) -> ReturnType {
      // code here
  }
  ```
- **Example:** `fn main()` - Entry point of program

### **Associated Function**
- **What:** Function attached to a type (like a static method)
- **Call with:** `Type::function()`
- **Examples:**
  - `String::new()` - Creates new String
  - `rand::thread_rng()` - Gets random number generator

### **Method**
- **What:** Function called on an instance with `.`
- **Call with:** `instance.method()`
- **Examples:**
  - `guess.trim()` - Removes whitespace
  - `guess.parse()` - Converts to another type
  - `guess.cmp(&secret_number)` - Compares values

### **Trait**
- **What:** Collection of methods that types can implement
- **Like:** Interfaces in other languages
- **Example:** `Rng` trait defines methods for random number generators
- **Usage:** `use rand::Rng;` brings trait into scope

---

## 🔗 References & Borrowing

### **Reference (`&`)**
- **What:** A way to refer to data without copying it
- **Syntax:** `&variable`
- **Why:** Efficient - no copying, multiple parts can access same data
- **Examples:**
  ```rust
  &guess               // Immutable reference
  &mut guess           // Mutable reference
  &secret_number       // Reference to compare
  ```

### **Mutable Reference (`&mut`)**
- **What:** Reference that allows modification
- **When:** Needed to let functions change your data
- **Example:**
  ```rust
  io::stdin().read_line(&mut guess)
  // ^^^^^^^^^ Allows read_line to modify guess
  ```

---

## 📦 Enums & Pattern Matching

### **Enum (Enumeration)**
- **What:** Type that can be one of several variants
- **Think:** Multiple choice - must be ONE of the options
- **Examples:**
  ```rust
  Ordering:  Less | Greater | Equal
  Result:    Ok(value) | Err(error)
  ```

### **Result<T, E>**
- **What:** Enum for operations that can succeed or fail
- **Variants:**
  - `Ok(value)` - Success, contains result
  - `Err(error)` - Failure, contains error info
- **Methods:**
  - `.expect("message")` - Gets value or crashes with message
  - Use `match` for proper error handling

### **Ordering**
- **What:** Result of comparing two values
- **Variants:**
  - `Ordering::Less` - First value is smaller
  - `Ordering::Greater` - First value is larger
  - `Ordering::Equal` - Values are equal
- **Get from:** `.cmp()` method

### **`match` Expression**
- **What:** Powerful control flow that pattern matches
- **Think:** Like switch/case but better
- **Syntax:**
  ```rust
  match value {
      Pattern1 => action1,
      Pattern2 => action2,
      Pattern3 => {
          // Multiple lines
          action3
      }
  }
  ```
- **Example:**
  ```rust
  match guess.cmp(&secret_number) {
      Ordering::Less => println!("Too small!"),
      Ordering::Greater => println!("Too big!"),
      Ordering::Equal => println!("You win!"),
  }
  ```

### **Pattern**
- **What:** Structure that values are matched against
- **Examples:**
  - `Ok(num)` - Matches Ok variant, extracts num
  - `Err(_)` - Matches any Err, ignores error value
  - `Ordering::Equal` - Matches exact variant

### **`_` (Underscore)**
- **What:** Catch-all pattern, matches anything
- **Use:** When you don't care about the specific value
- **Example:**
  ```rust
  match result {
      Ok(num) => num,
      Err(_) => continue,  // Don't care what error
  }
  ```

---

## 🎮 Control Flow

### **`loop`**
- **What:** Infinite loop that runs forever
- **Exit:** Use `break` to stop
- **Syntax:**
  ```rust
  loop {
      // This runs forever
      // Until you 'break'
  }
  ```

### **`break`**
- **What:** Exits the nearest loop
- **Use:** Stop looping when condition is met
- **Example:**
  ```rust
  loop {
      if guess == secret {
          println!("You win!");
          break;  // Exits loop
      }
  }
  ```

### **`continue`**
- **What:** Skips rest of current iteration, starts next one
- **Use:** Skip processing for invalid input
- **Example:**
  ```rust
  let num = match input.parse() {
      Ok(n) => n,
      Err(_) => continue,  // Skip to next loop iteration
  }
  ```

---

## 🖨️ Input/Output

### **`println!`**
- **What:** Macro that prints to screen with newline
- **Placeholders:** `{}` holds values
- **Examples:**
  ```rust
  println!("Hello, world!");
  println!("You guessed: {guess}");  // Variable in brackets
  println!("x = {x} and y = {}", y + 2);  // Mix both styles
  ```

### **`io::stdin()`**
- **What:** Gets handle to standard input (keyboard)
- **Returns:** `std::io::Stdin` type
- **Use:** Reading user input

### **`.read_line(&mut string)`**
- **What:** Method that reads a line of input
- **Does:** Appends input to the string (doesn't overwrite)
- **Returns:** `Result` (Ok or Err)
- **Example:**
  ```rust
  io::stdin()
      .read_line(&mut guess)
      .expect("Failed to read line");
  ```

---

## 🎲 Random Numbers (rand crate)

### **`rand::thread_rng()`**
- **What:** Gets a random number generator
- **Returns:** Random number generator for current thread
- **Seeded by:** Operating system

### **`.gen_range(start..=end)`**
- **What:** Generates random number in range
- **Syntax:** `1..=100` means 1 to 100 (inclusive)
- **Example:**
  ```rust
  let secret = rand::thread_rng().gen_range(1..=100);
  // Generates number from 1 to 100
  ```

### **Range Expression**
- **Inclusive:** `1..=100` includes 1 AND 100
- **Exclusive:** `1..100` includes 1 but NOT 100

---

## 🔧 String Methods

### **`.trim()`**
- **What:** Removes whitespace from start and end
- **Removes:** Spaces, tabs, newlines (`\n`), carriage returns (`\r`)
- **Example:** `"  42\n".trim()` → `"42"`
- **Why needed:** User input includes newline from pressing Enter

### **`.parse()`**
- **What:** Converts string to another type
- **Returns:** `Result<T, E>` (can fail)
- **Needs:** Type annotation to know what to convert to
- **Example:**
  ```rust
  let num: u32 = "42".parse().expect("Not a number!");
  ```

### **`.cmp(&other)`**
- **What:** Compares two values
- **Returns:** `Ordering` (Less, Greater, or Equal)
- **Example:**
  ```rust
  match guess.cmp(&secret_number) {
      Ordering::Less => println!("Too small!"),
      // ... more arms
  }
  ```

---

## 🎯 Key Programming Concepts

### **Macro**
- **What:** Special function that generates code
- **Identified by:** `!` at end of name
- **Examples:** `println!()`, `vec!()`, `panic!()`
- **Why:** Can do things normal functions can't

### **Type Inference**
- **What:** Rust figures out types automatically
- **Example:**
  ```rust
  let x = 5;  // Rust knows this is i32
  ```
- **Sometimes need hints:**
  ```rust
  let guess: u32 = "42".parse().expect("Error");
  //        ^^^^ Type annotation needed here
  ```

### **Error Handling**
- **`.expect("message")`** - Crash program with message if error
- **`match Result`** - Proper error handling
  ```rust
  match result {
      Ok(value) => // use value,
      Err(error) => // handle error,
  }
  ```

### **Comments**
- **Single line:** `// This is a comment`
- **Purpose:** Explain code to humans
- **Ignored by:** Rust compiler

---

## 🎓 Quick Reference Examples

### Reading User Input
```rust
use std::io;

let mut guess = String::new();

io::stdin()
    .read_line(&mut guess)
    .expect("Failed to read line");
```

### Converting String to Number
```rust
let guess: u32 = guess.trim().parse()
    .expect("Please type a number!");
```

### Comparing Values
```rust
use std::cmp::Ordering;

match guess.cmp(&secret_number) {
    Ordering::Less => println!("Too small!"),
    Ordering::Greater => println!("Too big!"),
    Ordering::Equal => println!("You win!"),
}
```

### Generating Random Number
```rust
use rand::Rng;

let secret_number = rand::thread_rng().gen_range(1..=100);
```

### Loop with Break
```rust
loop {
    // ... game logic ...
    
    if correct_guess {
        break;  // Exit loop
    }
}
```

### Error Handling with Match
```rust
let guess: u32 = match guess.trim().parse() {
    Ok(num) => num,           // Success: use number
    Err(_) => continue,       // Error: skip to next loop
};
```

---

## 💡 Common Patterns

### Creating New Empty String
```rust
let mut text = String::new();
```

### Reading Input Safely
```rust
io::stdin()
    .read_line(&mut input)
    .expect("Failed to read line");
```

### Converting & Handling Errors
```rust
let num: u32 = match input.trim().parse() {
    Ok(n) => n,
    Err(_) => continue,
};
```

### Comparing Two Values
```rust
match value1.cmp(&value2) {
    Ordering::Less => { /* value1 < value2 */ },
    Ordering::Greater => { /* value1 > value2 */ },
    Ordering::Equal => { /* value1 == value2 */ },
}
```

---

## 🚦 Learning Path

**After understanding these concepts, you'll be ready for:**
1. **Chapter 3:** Variables, data types, functions in depth
2. **Chapter 4:** Ownership (Rust's unique feature)
3. **Chapter 5:** Structs and methods
4. **Chapter 6:** Enums in detail

---

## 📝 Study Tips

1. **Type along:** Don't copy-paste, type the code yourself
2. **Break things:** Try changing code to see what happens
3. **Read errors:** Rust compiler gives helpful error messages
4. **Experiment:** Add your own features to the game
5. **Come back:** Reread glossary as you code

---

**Remember:** It's okay to not understand everything immediately. Learning Rust takes time, but it's worth it! 🚀
