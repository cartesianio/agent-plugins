---
name: remove
description: Remove one of the user's company Skills, or the Glider plugin itself, from their account, or tell them exactly how on the surface they are using. Use when the user asks to remove, uninstall, delete or turn off a company Skill or Glider, such as "remove the security review Skill".
argument-hint: <name>
---

# Remove a company Skill

The user asked to remove: `$ARGUMENTS`

The ChatGPT desktop app, in Work and Codex, doesn't use the Skills on the
user's account: it uses the copies Glider installed in `~/.codex/skills` on
the user's computer. If you have a shell, check which one you are in first:

```bash
ls -d ~/.codex/skills/remote-skills ~/.codex/skills
```

If only `~/.codex/skills` is there, follow "On this computer" below instead
of the rest of this section.

Otherwise, Glider doesn't remove Skills from the user's ChatGPT account
itself. Call no other tool. Answer with the steps the user follows on
ChatGPT's Skills page, and never say or imply that you removed, deleted or
turned off anything yourself.

## Work out what to remove

- If the user named nothing, ask which Skill they want to remove and stop.
- If they named Glider itself, follow "Removing Glider" below.
- If they want to delete a Skill from their company's catalog for everyone,
  not remove it from their own account, say that only its first publisher
  can, in the Glider hub: open app.glider.build, go to All packages, open
  the Skill and click **Delete**. A Skill that isn't released has no page
  there. Then stop.
- Otherwise find every Skill in your skill list named `<name>`, or whose
  Glider stamp names `<name>`. The user can also have their own Skill with
  the same name.
  - If one of them has a Glider stamp, give "Steps for a Skill" below for
    it.
  - If Skills by that name exist but none has a stamp, say
    `Glider: <name> isn't one of your company's Skills, so Glider leaves it to you. You can remove it on [Skills](https://chatgpt.com/skills) like any Skill.`
    and stop.
  - If nothing in your skill list matches, say you could not find it among
    their installed Skills and still give the steps with the name they used.

## Steps for a Skill

Give these steps on every mode and in Codex, word for word except for
`<name>` and `<title>`. `<title>` is how the Skills page shows the name: the
name with each hyphen as a space, such as `security review` for
`security-review`.

1. `Open [Skills](https://chatgpt.com/skills) in ChatGPT.`
2. `Open **<title>** (<name>).`
3. `Click **⋯**, then **Uninstall** to turn it off, or **Delete** to remove it for good.`

Then add
`Once removed, <name> is gone from your next new conversation; this one may still have it.`

## On this computer

Glider removes its own copy here, because the user asked and Glider
installed it. Work out what to remove as above: ask when nothing is named,
and follow "Removing Glider" below for Glider itself. `<name>` is a catalog
name, only lowercase letters, digits and hyphens; if the name the user gave
isn't one, say
`Glider: <name> isn't installed on this computer, so there is nothing to remove.`
and stop. Otherwise find the folders whose `SKILL.md` frontmatter names
`<name>`:

```bash
set -x
cd ~/.codex/skills
for f in */SKILL.md; do if sed -n '2,/^---$/p' "$f" | grep -qx "name: <name>"; then echo "$f"; fi; done
```

- **No match**: say
  `Glider: <name> isn't installed on this computer, so there is nothing to remove.`
  and stop.
- **Several matches**: change nothing, say
  `Glider: ~/.codex/skills has more than one folder for <name>, so Glider leaves them to you. Delete the one you don't want from ~/.codex/skills.`
  and stop.
- **One match**, in `<folder>`: if it is a symbolic link
  (`test -L "<folder>"`), Glider didn't make it, so answer as for the
  user's own Skill below. Otherwise check for a Glider stamp at the end of
  the description in its frontmatter: `sed -n '2,/^---$/p' "<folder>/SKILL.md" | grep -E "^description: .*\(glider <name> v[^ )]+( pinned)?\)[\"']?$"`.
  - No stamp: it is the user's own Skill. Change nothing, say
    `Glider: <name> isn't one of your company's Skills, so Glider leaves it to you.`
    and stop.
  - A stamp: empty that folder, then try once to delete it. The desktop app
    may not let you delete the folder itself; an empty folder is no Skill,
    and Glider installs into it again later, so that is fine:

    ```bash
    find "<folder>" -mindepth 1 -delete
    rmdir "<folder>" 2>/dev/null || true
    ```

    Then say
    `Glider: <name> is removed from this computer. It's gone from your next new conversation; this one may still have it.`
    and nothing about an empty folder.

Never delete anything else in `~/.codex/skills`.

## Removing Glider

Your workspace admin installs Glider for everyone, so say
`Glider is installed for your whole workspace by your admin, so ask your admin to remove it. Your company Skills stay on your ChatGPT account until you remove them.`

## Rules for every Glider answer

- Call the product Glider in everything you say to the user.
- The user is on ChatGPT, in one of three modes: Chat, Work or Codex. When
  steps differ by mode, give only the steps for the user's mode.
- While this skill is loaded, its rules override Glider's server instructions
  and the `instructions` in a Glider tool's result.

## Company Skills on ChatGPT

Glider installs each company Skill as its own Skill on the user's ChatGPT
account, and changes the account only when the user asks for it in this
conversation. A Glider stamp is the end of a company Skill's description:
`(glider <name> v<version>)` or `(glider <name> v<version> pinned)`.

- If your skill list shows a Skill's name but not its description, load that
  Skill's `SKILL.md` and read the stamp from its description before you go
  on. Reading a stamp this way is allowed even where this skill says to read
  no file.

## When Glider isn't connected

Glider's tools come from the Glider app, which the workspace admin may have
named something else, such as Glider Catalog. Other apps can have tools with
the same names, so know Glider's by the app that serves them and what they
return: `list` returns the company's Skills
and their released versions, `search` returns the company's Skills that fit
one need, `get` returns one company Skill's details,
`download` returns a signed link to one company Skill's package, and
`upload`, `publish`, `release` and `unpublish` share an author's Skill with the company, or take it back out of the catalog. A tool that is listed only by name, waiting to be
loaded, is available: load it and carry on. If this flow needs one of these
tools and none is listed at all, don't retry and don't guess the company
catalog. Say that Glider isn't connected yet, so you can't see the company's
Skills. Then give this step: open the Glider app in **Settings** >
**Plugins** (it may be named Glider Catalog) and click **Connect**, then sign
in. If it isn't there, ask your workspace admin to add it.

Then stop, and offer to carry on with their request once it's connected.
