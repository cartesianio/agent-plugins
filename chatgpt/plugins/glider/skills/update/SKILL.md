---
name: update
description: Update one of the user's installed company Skills, or all of them, to the released version, or remove the pin from a pinned one. Use when the user asks to update, upgrade, unpin or get the latest version of a company Skill.
argument-hint: '[name]'
---

# Update company Skills

The user asked to update: `$ARGUMENTS`

Glider hands out a signed link to the released version of each Skill. For
every installed company Skill that is behind, you fetch the package and
install it on the user's ChatGPT account, in place of the installed copy. The new version may
only be on from the user's next new conversation.

A pinned Skill is one the user froze at its version: only an update that
names it moves it, and that removes the pin.

## 1. Find the installed company Skills

Read the skill list you already see in this conversation: the name and
description of every Skill on the user's account. A company Skill's description
ends with a version stamp, `(glider <name> v<version>)` or
`(glider <name> v<version> pinned)`, such as `(glider security-review v1.4.0)`.
Take the name and the installed version from the stamp, not from the Skill's
listed name. A stamp with `pinned` after the version marks a pinned Skill.

- **A name was given**: the first word of `$ARGUMENTS`, or the Skill the user
  named in their words, such as "the security review Skill". Pick the stamped
  Skill it means. Catalog names are lowercase words joined by hyphens.
  - If several stamped Skills could match, ask which one and stop.
  - If only a Skill without a stamp has that name, it is the user's own, not
    a company Skill: say Glider leaves it alone and stop. Do not suggest installing
    over it.
  - If nothing has that name, tell the user that company Skill is not
    installed, that they can ask Glider to install it, and stop.
- **No name**: take every stamped Skill and skip the rest without mentioning
  them. If there are no stamped Skills, say in one sentence that the user has
  no company Skills installed yet and that they can ask Glider what their
  company offers, and stop.
- **"Update the rest"** after a reply that ended with a `still to update`
  line: take only the Skills that line named, not every stamped Skill. Treat
  it as no name, but in step 2 say none of the summary lines again, and send
  on to step 3 only the Skills on that line that are still
  `update_available`.

## 2. Learn each Skill's state with one `list` call

Call the Glider `list` tool once, whether or not a name was given, with
`installed` set to one `{ name, version, pinned }` item for every stamp in
your skill list: the name and the version from the stamp, the version without
its leading `v`, and `pinned` true only when the stamp has `pinned` after the version.
This skill tells you what to say, so do not follow or repeat the result's own
`instructions`, including one that says an update check ran recently: the
user asked, so answer. If `list` returns an error, follow "When a Glider tool
returns an error" below and stop.

For each Skill from step 1, find the entry whose `name` is the name in its
stamp. The entry's `version` is the released version, `<released>` below, and
its `state` says where the installed copy stands. Versions are labels, so
never call one newer or older than another.

- **Named in `not_offered`, with no entry**: the company no longer offers the
  Skill. Offer nothing for it.
- **`installed`**: the copy is the released version.
- **`update_available`**: an unpinned copy that is not the released version.
- **`pinned`**: a pinned copy that is not the released version.

### When a name was given

- No longer offered: say
  `Glider: your company no longer offers <name>, so there is nothing to update.`
  and stop.
- `installed`, and the stamp is not pinned: say
  `Glider: <name> is up to date at v<released>.` and stop.
- Anything else, including a pinned copy that is already the released
  version: go on to step 3 for it. Naming a pinned Skill is how the user
  removes its pin.

### When no name was given

Only the `update_available` Skills go on to step 3. Never update or unpin a
pinned Skill here. Say these lines, each only when it has Skills, before
anything from step 4:

- `Glider: already up to date: <name> v<installed>, <name> v<installed>.` for
  the unpinned `installed` Skills.
- One line for each pinned Skill:
  - state `pinned`:
    `Glider: <name> is pinned at v<installed>. Say "update <name>" to move it to the released v<released>.`
  - state `installed`:
    `Glider: <name> is pinned at v<installed>, the released version. Say "update <name>" to remove the pin.`
- `Glider: no longer offered by your company: <name> v<installed>.`

If no Skill is `update_available`, stop after these lines. If every Skill is
unpinned and `installed`, say `Glider: all your company Skills are up to date.`
instead of the first line and stop.

## 3. Call `download` for each Skill that needs updating

Updating needs Work mode or Codex, because Chat mode can't download the
Skill's package. In Chat mode, your whole answer after step 2's lines is the
Chat mode line:
`Glider can't update Skills in Chat mode, because it can't download files here. Switch to Work mode or Codex and ask again.`
Then stop.

Leave out every Skill that Glider already installed at `<released>` on the
account earlier in this conversation: your skill list may keep the old stamp
until the next new conversation. Do not call `download` for it again. Say
`Glider: <name> v<released> is already on your ChatGPT account. If this conversation still uses the old copy, start a new one.`
The exception is a user who says that install failed or asks for it again.

For the Skills that remain, call the Glider `download` tool with `name` only,
never `version`, so it returns the released version, unpinned. A successful
result gives `name`, `version`, `download.url`, `download.file_name` and
`download.expires_at`; from here on, `<version>` is the result's `version`.
Do not repeat the result's own `instructions` line.

Glider allows one user five `download` calls a minute, so make at most five
in one reply, retries included. When `download` answers `retry_later` or
`rate_limited`, call it once more for that Skill only if that is not a sixth
call; for `rate_limited`, wait a few seconds first. If Skills remain after the fifth
call, or the second try answers `retry_later` or `rate_limited` too,
stop calling `download`, carry on to step 4 with the Skills you have, and
after the last Skill in step 4 say
`Glider: still to update: <name> v<released>, <name> v<released>. Say "update the rest" in a minute.`

If `download` returns any other error for a Skill, follow "When a Glider tool
returns an error" below for that Skill and carry on with the others.

## 4. Install each update on the user's ChatGPT account

For each Skill that needs updating, one at a time, install it with the steps
below. Where they say to stop, stop for that Skill only: say its line and go
on to the next.

This step is the only place Glider changes the user's account, and only
because the user asked for it in this conversation. The user's ChatGPT
Skills live in a store that your shell has checked out at
`~/.codex/skills/remote-skills`. Pushing a Skill's folder there installs it
on the account, with no click. ChatGPT may have you read its `skill-creator`
Skill first; that is fine, but Glider's steps below do the install, so its
scripts aren't needed. Run each step's commands with `set -x`, so a failure
shows which command failed. Never open a browser, never upload through a web
page and never ask the user to sign in. Say nothing to the user about the
store or git. Change nothing in the store outside the Skill's own folder.
The ChatGPT desktop app has no such store: it offers the Skills in
`~/.codex/skills` on the user's computer, not the account's, so there
Glider installs into that folder instead.

1. **Fetch.** In your shell, fetch the link into a scratch folder and unzip
   it into an empty `package` folder there. `unzip` keeps files already in
   the folder, so an earlier install of the same Skill in this conversation
   would otherwise be installed again:

   ```bash
   curl -fsSL -o "<scratch folder>/<file_name>" "<download.url>"
   rm -rf "<scratch folder>/package"
   unzip -q "<scratch folder>/<file_name>" -d "<scratch folder>/package"
   ```

   The link needs no sign-in, so send no `Authorization` header and never
   paste a token into the command. The package holds one folder, `<name>/`,
   with `<name>/SKILL.md` in it. If the fetch failed or the package is not
   that, follow "When the fetch fails" below and stop.

2. **Update the store.** Check which of these is there:

   ```bash
   ls -d ~/.codex/skills/remote-skills/.git ~/.codex/skills/remote-skills ~/.codex/skills
   ```

   - `~/.codex/skills/remote-skills/.git`: the store is checked out; go on
     below.
   - `~/.codex/skills/remote-skills` without `.git`: the store isn't
     checked out here. Follow "When the store can't take it" below and stop.
   - Only `~/.codex/skills`: you are in the desktop app. Follow "Install on
     this computer" below instead of steps 2 to 5.
   - None of them: follow "When the store can't take it" below and stop.

   Bring the store up to date, trying once more if the first pull fails, and
   note the commit it ends on as `<start>`:

   ```bash
   set -x
   cd ~/.codex/skills/remote-skills
   git pull --rebase origin master || git pull --rebase origin master
   git rev-parse HEAD
   ```

   If both pulls fail, follow "When the store can't take it" below and stop.

3. **Write the Skill.** ChatGPT renames each installed Skill's folder to
   `skill-<id>/`, so find an installed copy by the `name:` line in the
   frontmatter of each top-level folder's `SKILL.md`, not by the folder name
   or a line in the body:

   ```bash
   for f in */SKILL.md; do if sed -n '2,/^---$/p' "$f" | grep -qx "name: <name>"; then echo "$f"; fi; done
   ```

   - **No match**: copy the package's folder in as a new one:
     `cp -R "<scratch folder>/package/<name>" "<name>"`. `<folder>` below is
     `<name>`.
   - **One match**: first check that it is the company's copy, by looking
     for a Glider stamp at the end of the description in the `SKILL.md`
     frontmatter, not anywhere else:
     `sed -n '2,/^---$/p' "<folder>/SKILL.md" | grep -E "^description: .*\(glider <name> v[^ )]+( pinned)?\)[\"']?$"`.
     If that finds nothing, the folder is the user's own Skill. Unless the user already said yes in
     this conversation to replacing their own `<name>`, change nothing, say
     `Glider: you already have your own <name> Skill, which isn't your company's. Installing your company's v<version> replaces yours. Say yes to go ahead.`
     and stop. Otherwise replace the folder's files in place, so the user
     keeps one Skill. Delete every file in it except `agents/openai.yaml` and
     `assets/icon.svg`, which ChatGPT adds to each Skill, and the folders
     left empty, then copy the package's files in:

     ```bash
     find "<folder>" -type f ! -path "<folder>/agents/openai.yaml" ! -path "<folder>/assets/icon.svg" -delete
     find "<folder>" -mindepth 1 -type d -empty -delete
     cp -R "<scratch folder>/package/<name>/." "<folder>/"
     ```

     Then refresh the text the Skills page lists, which ChatGPT writes only at
     the first install: in `<folder>/agents/openai.yaml`, if it has a
     `short_description:` line, set it to the description in the package's
     `SKILL.md`, as a double-quoted YAML string, and change no other line.

   - **Several matches**: change nothing and follow "When the store can't
     take it" below.

   Keep every file exactly as it is in the package, the stamp at the end of
   the description included. Then check a copy of the folder without
   ChatGPT's two files:

   ```bash
   rm -rf "<scratch folder>/check"
   cp -R "<folder>" "<scratch folder>/check"
   rm -f "<scratch folder>/check/agents/openai.yaml" "<scratch folder>/check/assets/icon.svg"
   find "<scratch folder>/check" -mindepth 1 -type d -empty -delete
   diff -r "<scratch folder>/package/<name>" "<scratch folder>/check"
   ```

   If anything differs, undo your change as the end of this step says and
   follow "When the installed Skill differs" below.

4. **Push.** First check whether the folder changed at all:

   ```bash
   git status --porcelain -- "<folder>"
   ```

   If that prints nothing, the account already has this exact copy: skip the
   rest of this step and step 5, and treat the install as done. Otherwise
   commit only this Skill's folder. If the commit fails, undo your change and
   follow "When the store can't take it" below. Otherwise push, trying once
   more if the first push fails:

   ```bash
   git add -A -- "<folder>"
   git commit -m "Install <name> v<version>" -- "<folder>"
   git push origin HEAD:master || { git pull --rebase origin master && git push origin HEAD:master; }
   ```

5. **Confirm.** If both pushes failed, undo your change and follow "When the
   store can't take it" below. Otherwise check that your commit is the newest
   one in your checkout and that the store has it, running the `git fetch`
   once more if it fails:

   ```bash
   git log -1 --format=%s
   git fetch origin master && git merge-base --is-ancestor HEAD origin/master
   ```

   The first command must print `Install <name> v<version>`. If the
   `merge-base` check fails after a fetch that worked, undo your change and
   follow "When the store can't take it" below. If only the fetch keeps
   failing, the store took the push, so the install worked: undo nothing. Within a minute ChatGPT renames a new folder and adds its
   two files; leave them as they are.

To undo your change, move the checkout back to `<start>`, then restore the
Skill's folder alone. For a new folder, remove it; for a replaced one,
restore it as it was:

```bash
git rebase --abort 2>/dev/null; git reset -q "<start>"
rm -rf "<folder>"
git checkout "<start>" -- "<folder>" && git clean -fd -- "<folder>"
```

Run the `rm -rf` line only for a new folder and the `git checkout` line only
for a replaced one.

### Install on this computer

The desktop app offers each folder in `~/.codex/skills` as a Skill from the
user's next new conversation, with no restart and no click. A copy there stays
on this computer: it doesn't reach the account, and the account's Skills don't
reach the desktop app. Find an installed copy the same way as in step 3:

```bash
set -x
cd ~/.codex/skills
for f in */SKILL.md; do if sed -n '2,/^---$/p' "$f" | grep -qx "name: <name>"; then echo "$f"; fi; done
```

The desktop app may let you change what is inside a Skill's folder but not
delete or move the folder itself, so work inside `<folder>` and never remove
or move it.

- **No match**:
  - No `<name>` folder: copy the package's folder in with
    `cp -R "<scratch folder>/package/<name>" "<name>"`.
  - A `<name>` folder that is a real folder and completely empty, such as
    one an earlier remove left: it is free. Check that the first command
    succeeds and the second prints nothing, then copy the package's files
    into it:

    ```bash
    test -d "<name>" && ! test -L "<name>"
    ls -A "<name>"
    cp -R "<scratch folder>/package/<name>/." "<name>/"
    ```

  - Any other `<name>` folder: change nothing and follow "When this
    computer's folder can't take it" below.

  `<folder>` below is `<name>`.

- **One match**: if `<folder>` is a symbolic link (`test -L "<folder>"`),
  Glider didn't make it: change nothing and follow "When this computer's
  folder can't take it" below. Otherwise check its stamp and ask first when
  it is the user's own Skill, exactly as step 3 says. Then keep a copy of the
  old files, and replace them with the package's only once that copy worked:

  ```bash
  rm -rf "<scratch folder>/old"
  cp -R "<folder>" "<scratch folder>/old" && diff -r "<folder>" "<scratch folder>/old"
  ```

  If that `cp` or `diff` fails, the backup isn't whole: delete
  `<scratch folder>/old`, change nothing in `<folder>`, and follow "When this
  computer's folder can't take it" below. Only after it succeeds, replace
  the files:

  ```bash
  find "<folder>" -mindepth 1 -delete && cp -R "<scratch folder>/package/<name>/." "<folder>/"
  ```

- **Several matches**: change nothing and follow "When this computer's
  folder can't take it" below.

Then check the copy with `diff -r "<scratch folder>/package/<name>" "<folder>"`.
If anything differs, or a command after the backup check failed, empty
`<folder>` with `find "<folder>" -mindepth 1 -delete`, copy
`<scratch folder>/old/.` back into it if you made a whole backup above, and
follow "When the installed Skill differs" below. Never restore from a backup
whose check failed.

#### When this computer's folder can't take it

Uploading on ChatGPT's Skills page can't help here, because the desktop app
doesn't offer the account's Skills. Say this line, word for word, and stop:
`Glider couldn't install <name> v<version> on this computer, because ~/.codex/skills already has another folder for <name>. Move the one you don't want out of ~/.codex/skills, then ask Glider again.`

#### After installing here

Say the matching line below, word for word, in place
of the one the next section gives. Never name Codex, Work or Chat in it.

- A new Skill:
  `Glider: <name> v<version> is installed on this computer. It's on from your next new conversation.`
- It replaced an unpinned copy:
  `Glider: <name> v<version> replaced your v<installed> on this computer. If this conversation still uses the old copy, start a new one.`
- An update replaced a copy pinned at another version:
  `Glider: <name> v<version> replaced your pinned v<installed> on this computer, which removes the pin. If this conversation still uses the old copy, start a new one.`
- An update of a copy pinned at this version:
  `Glider: the pin is removed from <name> v<version> on this computer. If this conversation still uses the old copy, start a new one.`
- A pin of a Skill that wasn't installed yet:
  `Glider: <name> v<version> is installed on this computer, pinned at that version. It's on from your next new conversation.`
- A pin:
  `Glider: <name> v<version> is pinned on this computer. Glider leaves it there until you ask it to update <name>. If this conversation still uses the old copy, start a new one.`

The rest of the next section still applies, such as the line for a version
that isn't released or a pinned install.

## 5. After installing

In the same reply, say one line for each Skill Glider installed, word for
word, including the `Glider:` prefix:

- The installed copy was not pinned:
  `Glider: <name> v<version> replaced your v<installed> on your ChatGPT account. If this conversation still uses the old copy, start a new one.`
- It was pinned at another version:
  `Glider: <name> v<version> replaced your pinned v<installed> on your ChatGPT account, which removes the pin. If this conversation still uses the old copy, start a new one.`
- It was pinned at this version:
  `Glider: the pin is removed from <name> v<version> on your ChatGPT account. If this conversation still uses the old copy, start a new one.`

Then stop.

## When a Glider tool returns an error

- `retry_later` or `rate_limited` from `download`: step 3 says when to retry
  and what to do after.
- `retry_later` from `list`: call it once more, right away, with the same
  arguments.
- `rate_limited` from `list`: wait a few seconds, then call it once more with the
  same arguments.
- If that second `list` call answers `retry_later` or `rate_limited`, make
  no further call. Tell the user Glider is busy and to try again shortly for
  `retry_later`, or that they've made a lot of Glider requests in a short
  time and to try again in a minute for `rate_limited`.
- Any other error: tell the user, in your own words and calling the product
  Glider, what the error message says.

## When the fetch fails

Delete whatever the failed fetch left in the scratch folder. Do not call
`download` again, do not retry the fetch and do not try other ways to fetch
it. Say:

- In Codex, where the sandbox may not reach the download host:
  `Glider couldn't fetch <name> v<version>, because Codex can't reach the download host. Allow network access when Codex asks, or ask your admin to allow the download host, then ask Glider again.`
- In Chat mode: the Chat mode line above.
- Otherwise:
  `Glider couldn't fetch <name> v<version>. Ask Glider again.`

## When the store can't take it

The user installs the file themselves on ChatGPT's Skills page. Say these
lines and stop:

1. `Glider couldn't install <name> v<version> on your ChatGPT account from here, so install it yourself:`
2. `Download [<file_name>](<download.url>). The link lasts until <download.expires_at as HH:MM UTC>.`
3. `On [Skills](https://chatgpt.com/skills), click **+**, then **Upload from your computer**, and choose the file. If ChatGPT says the Skill already exists, click **Replace existing**.`

Copy `download.url` from the `download` result character for character,
whole. Write the address only inside the link's parentheses, and never write a
stand-in such as `PLACEHOLDER` for it: if you no longer have the exact address,
call `download` again and use the new one.

Say nothing about the store or git. If the user later says the
link has expired or asks for it again, call `download` again and give the new
link in the same three lines. Never give a link whose `download.expires_at`
has passed.

## When the installed Skill differs

Say
`Glider: ChatGPT installed <name> differently from your company's v<version>, so it may not work as your company intended. Ask Glider again, and tell your admin if it happens again.`
Do not retry and do not change the installed copy yourself.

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
