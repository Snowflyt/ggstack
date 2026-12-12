# ggstack

Opinionated skills for coding agents.

> Be generous with implementation effort. Be stingy with lasting complexity.

## Skills

| Skill | What I keep telling my agents |
| --- | --- |
| [nomoreshit](skills/nomoreshit/SKILL.md) | Before you add an abstraction, tell me what I can stop thinking about. If we own every caller, who’s this compatibility shim for? |
| [im-human-8-6b](skills/im-human-8-6b/SKILL.md) | I just got back from lunch. My context window is one screen. Assume I know the subject but lost my place. |
| [read-their-code](skills/read-their-code/SKILL.md) | I can guess too. Go read their code and find out how they actually did it. |
| [review-loop](skills/review-loop/SKILL.md) | Ask another model to review your patch. Stop when you’re arguing about taste. |
| [skillcraft](skills/skillcraft/SKILL.md) | Write skills for capable agents. A/B test on real tasks. If they do just as well without a sentence, cut it. Especially if it sounds clever. |
| [toolcraft](skills/toolcraft/SKILL.md) | Design CLIs for capable agents who already know `git`, `grep` and `jq`. If five of them reach for the same nonexistent flag, they’ve probably just named it. |

## Install

Pick the skills you want in the installer.

```sh
npx skills add Snowflyt/ggstack
```

Or install one skill globally.

```sh
npx skills add Snowflyt/ggstack --skill nomoreshit -g
```

You can also copy any folder under [skills/](skills/) into `~/.claude/skills/` or `~/.agents/skills/`.

## Credits

Inspired by [Theo’s tstack](https://github.com/t3dotgg/tstack) and [antirez’s writing on cognitive load](https://antirez.com/news/124). [im-human-8-6b](skills/im-human-8-6b/SKILL.md) also draws on [i-have-adhd](https://github.com/ayghri/i-have-adhd) and [unslop](https://github.com/poteto/plugins/blob/74dd2291e8e37b12fd6dc49b2acbd655c6bdaf12/pstack/skills/unslop/SKILL.md).

[MIT](LICENSE)
