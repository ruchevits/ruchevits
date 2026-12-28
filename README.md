AI agents can write much of the code without the codebase falling apart, as long as something keeps the rules. I'm building two tools that do, and use them on my own projects every day.

### Spira knows the codebase

It reads the structure from the code: what each part may use, and what a change will reach. Here a branch breaks a rule:

```console
$ spira violation list
dependency_not_allowed  crates/domain/orders: depends on
crates/adapters/storage (normal), but crates/domain may not
depend on crates/adapters
violations: 1 found
```

[More about Spira](https://ruchevits.com/operating-model/spira/?utm_source=github&utm_campaign=readme)

### Myrmex decides what agents may do

It checks an agent's action against my rules, not the agent's. Here one tries to push:

```console
$ git push origin main
myrmex: strict mode refused this command (refused `git push`):
not run by agents here; a script that runs it is the same act;
ask the coordinator. Nothing ran, and this refusal holds nothing.
```

[More about Myrmex](https://ruchevits.com/operating-model/myrmex/?utm_source=github&utm_campaign=readme)

### Field notes

- [How to blow up your codebase with AI agents (and how not to)](https://ruchevits.com/notes/ai-agents-blow-up-your-codebase/?utm_source=github&utm_campaign=readme)
- [Every action asked first: why an AI agent's rules shouldn't live in its prompt](https://ruchevits.com/notes/ask-before-every-action/?utm_source=github&utm_campaign=readme)
- [Boundaries a machine checks: how agreed architecture survives a thousand reasonable shortcuts](https://ruchevits.com/notes/boundaries-a-machine-checks/?utm_source=github&utm_campaign=readme)

[All the notes](https://ruchevits.com/notes/?utm_source=github&utm_campaign=readme)

If you have something to build or repair, [write to me](https://ruchevits.com/contact/?utm_source=github&utm_campaign=readme).
