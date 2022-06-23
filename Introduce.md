# What is AVSI

AVSI is an experimental compiler based on LLVM. Programmers can write it with a shell-like grammer

Here are some features of AVSI

- AVSI is a procedure oriented language
- AVSI is a module based language. module will be built automatically
- The types of variables are all automatically decuced. No need to write types
- I named the language as sl(simple language)

# Get started 

Write the following sl code and save as main.sl

```shell
mod com::avsi::main

import std::io

export function entry() -> i32 {
    std::io::printStr("Hello World!\n")
    return 0
}
```

Then open shell executing the following commmand to compile and run the code

```shell
$ avsi ./main.sl
$ gcc ./build/main.o -lavsi
$ ./a.out
Hello World!
```