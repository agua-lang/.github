<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agua-lang/.github/main/profile/logo-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/agua-lang/.github/main/profile/logo.png">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agua-lang/.github/main/profile/logo-dark.webp">
  <img src="https://raw.githubusercontent.com/agua-lang/.github/main/profile/logo.webp" alt="Agua: a square glass with a wave of blue water" width="440">
</picture>

**A programming language for coding agents.**

Agua is pure and compiled, and its compiler is written in Agua. A function's signature says what it needs, how it can fail and what it promises, so nobody has to read the body to trust the call.

```rust
fn withdraw(account: Account, amount: Int) -> Account
  fails BankError
  requires amount > 0
  ensures result.balance == account.balance - amount
```

- **Mathematical proofs.** `agua prove` shows that a function keeps its promises for every input. Where a proof is out of reach, `agua test` hunts for an input that breaks them, and nobody has to write the test.
- **Hot reloading like Clojure's** *(Linux today, macOS and Windows coming)*. Change the code while the program runs and it carries on with its state, even when a type changes. An edit with a mistake is never loaded.
- **Builds you don't wait for.** Agua writes machine code itself, compiles in parallel and recompiles only what changed. It builds its own compiler in about 50 ms on a 16-core Linux machine.
- **Tiny programs.** Printing a line takes 4.5 KB, less than the same program written with Zig's standard library.
- **Concurrency like Erlang's** *(designed, coming)*. Isolated processes that own their state and exchange messages, with no locks and no shared memory.
- **One program, every platform** *(Linux and macOS today)*. Windows, WebAssembly, the web and phones are coming.

## Try it

```sh
mise use -g github:agua-lang/agua@0.1.0
```

There are binaries for Linux on x86-64 and ARM64, and for macOS on Apple silicon. On Linux you need nothing else, unless you use `--optimize`, which runs clang. On macOS, Agua still needs clang, which we are removing. Windows is next.

Agua is an experiment, so expect everything to change. Start with the [language guide](https://github.com/agua-lang/agua/blob/main/docs/language.md), the [design notes](https://github.com/agua-lang/agua/blob/main/docs/design.md) or the [roadmap](https://github.com/agua-lang/agua/blob/main/docs/roadmap.md).
