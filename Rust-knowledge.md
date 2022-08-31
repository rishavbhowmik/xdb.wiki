### Linking same level mods

You can link assets of same package.

<img width="1241" alt="Linking same level lib in main" src="https://user-images.githubusercontent.com/80034794/177004343-d4ad2813-f9cb-4480-8a03-c6db31f8ae1d.png">

We can do something similar within the same mod

All of your top level module declarations should go in main.rs

<img width="1871" alt="Linking same level mod" src="https://user-images.githubusercontent.com/80034794/177005007-724a984e-0b2c-4289-98bf-e15478511d7a.png">


### Creating macros

Check [syn](https://docs.rs/syn/latest/syn/)

### Need to review if we can skip compilation of debug code for prod

Currently we have used

```rs
 if matches!(ENV, Env::Dev | Env::Test) {
   // check for error
   // return Err(<some error>)
 }
```

### Iter zip

When traversing an array you can use zip to pair another array into it.

[std::iter::Zip](https://doc.rust-lang.org/std/iter/struct.Zip.html)

```rs
let a = [1, 2, 3]
let b = [11, 12, 13]

for (a_i, b_i) in a.iter().zip(b()) {
  // -> (1, 11)
  // -> (2, 12)
  // -> (3, 13) 
}
```

### Closures `|| { }`

https://doc.rust-lang.org/book/ch13-01-closures.html

```rs
fn add_more(num: usize) -> impl FnOnce() -> usize {
    move || {
        println!("func{}", num.clone());
        num.clone()
    }
}

fn main() {
    let mut funcs = vec![];

    funcs.push(add_more(1));
    funcs.push(add_more(2));
    funcs.push(add_more(3));

    let mut sum = 0;
    for func in funcs {
        sum += func();
    }
    
    println!("{}", sum);
}
```