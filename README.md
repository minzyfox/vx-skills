# vx-skills

Agent skills for writing [Vx](https://github.com/vx-lang/Vx). Each folder is one skill: a
`SKILL.md` and the files it refers to. A skill depends on no repository, so it works in any Vx
project as it is.

| Skill | What it is for |
|---|---|
| [vx-idioms](vx-idioms/SKILL.md) | Idiomatic Vx: capabilities, provenance, errors, ownership, contracts, tasks, devices, unsafe code and style. With two example programs that compile and run. |

## Use

Copy a skill's folder into a project's `.claude/skills/`, or into `~/.claude/skills/` for every
project:

```sh
cp -R vx-idioms /path/to/project/.claude/skills/
```

The examples run with `vxc` from their folder, such as `vxc vx-idioms/examples/contracts.vx`.

## See also

- [Vx for Rust programmers](https://vxlang.org/docs/for-rust-programmers.html), in the Vx book.
- [vx-guides](https://github.com/vx-lang/qwen-vx/tree/main/docs/vx-guides), guides that teach a
  model to write Vx, one for each kind of program.
