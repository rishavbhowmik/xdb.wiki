### Linking same level mods

You can link assets of same package.

<img width="1241" alt="Screenshot 2022-07-02 at 7 37 32 PM" src="https://user-images.githubusercontent.com/80034794/177004343-d4ad2813-f9cb-4480-8a03-c6db31f8ae1d.png">

We can do something similar within the same mod

All of your top level module declarations should go in main.rs

<img width="1871" alt="Screenshot 2022-07-02 at 8 01 37 PM" src="https://user-images.githubusercontent.com/80034794/177005007-724a984e-0b2c-4289-98bf-e15478511d7a.png">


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

Check implementation here:


<img width="750" alt="Screenshot 2022-07-03 at 9 11 39 PM" src="https://user-images.githubusercontent.com/80034794/177046960-146bf655-de08-4c50-a167-77eed3fcf9d9.png">

