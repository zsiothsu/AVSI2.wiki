# Syntax

Let's analyze the following code to understand sl

```shell
mod com::avsi::main

import std::io

export function entry() -> i32 {
    std::io::printStr("Hello World!\n")
    return 0
}
```