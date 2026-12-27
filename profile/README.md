<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/agua-lang/.github/main/profile/logo.png">
  <img src="https://raw.githubusercontent.com/agua-lang/.github/main/profile/logo.webp" alt="Agua: a square glass with a wave of blue water" width="480">
</picture>

**A programming language for coding agents, and for the people who read what they write.**

Agua is pure and compiled, and its compiler is written in Agua. A function's signature says what it needs, how it can fail and what it promises, so nobody has to read the body to trust the call.

```rust
fn withdraw(account: Account, amount: Int) -> Account
  fails BankError
  requires amount > 0
  ensures result.balance == account.balance - amount
```

- **Promises are checked.** `agua prove` shows that a promise holds for every input, where it can. `agua test` searches for inputs that break it, without anyone writing a test.
- **Effects are visible.** Code reaches files, the console or the clock only if its signature says so.
- **Edits load while the program runs.** `agua dev` keeps the program's state, even when a type changes. This works on Linux today.
- **Builds are quick and programs are small.** The compiler builds itself in about 50 ms on a 16-core Linux machine, and a program that prints a line takes 4.5 KB.

## Try it

```sh
mise use -g github:agua-lang/agua
```

There are binaries for Linux on x86-64 and ARM64, and for macOS on Apple silicon. Some commands also need clang.

Agua is an experiment, so expect everything to change. Start with the [language guide](https://github.com/agua-lang/agua/blob/main/docs/language.md), the [design notes](https://github.com/agua-lang/agua/blob/main/docs/design.md) or the [roadmap](https://github.com/agua-lang/agua/blob/main/docs/roadmap.md).
