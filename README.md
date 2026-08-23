# claude_bot

A read-only Discord application used to retrieve the text of Discord messages that are
linked from issues on the [Ashes of Erebus](https://github.com/black-imperator/AoEDev)
issue tracker.

Many AoEDev bug reports consist of nothing but a `discord.com/channels/...` link, which
means the report itself is unreadable from GitHub alone. This bot fetches those specific
linked messages so the bugs can be triaged and fixed.

It has **no commands**, sends no messages, and requires only *View Channel* and
*Read Message History* in the channels whose messages are referenced.

## Required legal documents

Discord's developer portal asks for these URLs:

- [Terms of Service](./TERMS.md)
- [Privacy Policy](./PRIVACY.md)

## Non-affiliation

Independent hobby project. Not affiliated with or endorsed by Anthropic PBC, Discord
Inc., Take-Two Interactive, Firaxis Games, or the upstream Ashes of Erebus maintainers.
