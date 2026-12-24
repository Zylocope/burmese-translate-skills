# Burmese Translate Skills

Three skills that help Claude translate English into Burmese that sounds natural, not stiff.

| Skill | Use it for |
|---|---|
| `myanmar-colloquial-translate` | Chat, captions, subtitles, social posts |
| `myanmar-literary-translate` | Novels, short stories, any fiction |
| `myanmar-nonfiction-translate` | Self-help, history, science, business, reports |

## Example

| English | Burmese |
|---|---|
| I'm hungry, let's go eat something | ဗိုက်ဆာလိုက်တာ ငါတို့ တခုခုသွားစားရအောင် |
| Can you send me the file when you get a chance? | ဖိုင်ရရင် ငါ့ကို ပို့ပေးလို့ရလား |

## Install

**Claude Code**

```
npx skills add Zylocope/burmese-translate-skills
```

**Claude app or claude.ai**

1. Download the `SKILL.md` you want from the `skills` folder.
2. Upload it at claude.ai, in the Skills part of Settings.

Then ask: *Translate this to casual Burmese: ...*

## Good to know

- The casual skill is the most tested. Its examples were corrected by a native speaker.
- The nonfiction skill has not been tested on formal academic papers yet.
- Found a line that sounds unnatural? Open an issue with the English, the Burmese, and how you would say it.

## Credits

- Literary rules come from studying Mya Than Tint's translation of *Gone with the Wind* (လေရူးသုန်သုန်).
- Nonfiction rules come from studying Burmese editions of *Sapiens* and *The Subtle Art of Not Giving a F\*ck* (translated by ချမ်းမြေ့ဝင်း).
- Some early ideas came from [Sagar](https://github.com/saturngod/Sagar) by saturngod.

No book text is included, only short word examples.

## Licence

MIT. Use it, change it, share it. Just keep the licence note.
