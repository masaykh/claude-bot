# Privacy Policy — claude_bot

**Effective date:** 2026-08-23

This policy explains what `claude_bot` ("the Bot") reads, why, and what happens to it.
It is written to be accurate rather than broad: the Bot is a small, single-purpose
read-only tool, and this document deliberately does not reserve rights the Bot does
not exercise.

## 1. Who operates the Bot

The Bot is operated by an individual maintainer contributing to the
[Ashes of Erebus](https://github.com/black-imperator/AoEDev) mod for
*Sid Meier's Civilization IV: Beyond the Sword*.

Contact: **masaykh@gmail.com**

The Bot is not a company, not a hosted service, and has no staff.

## 2. What the Bot is for

Bug reports for Ashes of Erebus are frequently filed on GitHub as nothing but a link
to a Discord message. The Bot exists to retrieve the text of those specific linked
messages so the report can actually be read and the bug fixed.

## 3. What data the Bot accesses

When a GitHub issue references a Discord message, the Bot requests that message and a
small window of surrounding messages (for context) from the Discord API. For those
messages only, it accesses:

- message text content;
- the author's Discord username and display name;
- the message timestamp and message/channel/guild IDs;
- filenames and URLs of attachments, and text of embeds.

The Bot does **not**:

- listen to, log, or archive channels on an ongoing basis;
- read direct messages;
- read voice channels or record audio;
- collect email addresses, IP addresses, payment details, or any special-category data;
- build profiles of users;
- track users across servers.

The Bot has no commands and never sends, edits, or deletes messages. It only performs
read requests against messages that were explicitly linked from a public issue tracker.

## 4. Where the data goes

Retrieved message text is stored in a local database file on the maintainer's own
computer, alongside the corresponding GitHub issue, so the report can be re-read while
the bug is being investigated. There is no server, no cloud database, and no hosting
provider holding this data.

The data is **not** sold, rented, published, shared with third parties, used for
advertising, used for analytics, or used to train machine-learning models.

Quotations from a retrieved message may appear in a public GitHub issue comment or
commit message where doing so is necessary to explain a bug or its fix — for example,
a pasted error message or a description of what the reporter observed. Where the
substance can be conveyed without it, identifying detail is omitted.

## 5. Retention

Retrieved message text is kept while the relevant issue is open, and deleted when the
local triage database is no longer needed. There is no fixed maximum retention period,
because the underlying work is volunteer-driven and open-ended. You may request
deletion at any time (see §7).

## 6. Legal basis and Discord's role

Processing rests on the legitimate interest of the mod's maintainers in reading bug
reports voluntarily submitted to them, in messages posted in a community server whose
administrators authorised the Bot.

Discord Inc. remains the platform provider for all message data; the Bot's access is
governed by the
[Discord Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service)
and
[Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy).
Discord's own handling of your data is covered by the
[Discord Privacy Policy](https://discord.com/privacy).

## 7. Your rights

Write to **masaykh@gmail.com** to:

- ask what stored data, if any, relates to your messages;
- request a copy of it;
- request its correction or deletion;
- object to the processing.

Requests are handled manually and honoured unless doing so would require deleting a
public GitHub issue authored by someone else. Deletion of locally stored text is
straightforward and will be done on request.

A server administrator can end all access immediately by removing the Bot from the
server. Doing so stops any further retrieval.

## 8. Children

Discord requires users to be at least 13 years old, or older where local law demands
it. The Bot is not directed at children and does not knowingly retain data from users
below Discord's minimum age.

## 9. Security

Stored data resides on the maintainer's own machine under their operating-system user
account. The bot token used for API access is kept outside version control. Given the
Bot's scale, no formal certification or audit programme is claimed.

## 10. International transfer

The maintainer reads and stores this data on a personal computer, which may be located
in a different country from where a message was posted. No onward transfer to any
third party occurs.

## 11. Changes

If this policy changes materially, the effective date above is updated and the change
is visible in this file's Git history. Continued presence of the Bot in a server after
a change constitutes the server administrators' acceptance of it.

## 12. Non-affiliation

`claude_bot` is an independent hobby project. It is not affiliated with, endorsed by,
or sponsored by Anthropic PBC (the maker of Claude), Discord Inc., Take-Two
Interactive, Firaxis Games, or the maintainers of the upstream Ashes of Erebus
project.
