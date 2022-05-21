- When publishing a ZIM, it's important to pay attention to its metadata as those are the way other people will distinguish it from other content.
- [Metadata](https://wiki.openzim.org/wiki/Metadata) lists the common and required metadata expected for a ZIM file.
- **None of them needs to be unique**. ZIMs already includes an identifier (called ID that is a [UUID](https://en.wikipedia.org/wiki/UUID)) that is generated automatically during creation. It doesn't diminishes the value of the other metadata though. You still want readers to easily and confidently choose ZIMs according to those.
- Choosing good and appropriate metadata can be difficult, but it's not what this document is about.

This document is about **setting valid `Name` metadata and filename for openZIM-created ZIMs** (usually via the Zimfarm).

## Why do we care?

- We create thousands of ZIMs every month. Convention is **essential** to be able to automate some tasks.
- Convention means applying a pattern, so no need to *find* what to use: simpler, faster.
- We use `Name` metadata to match Zimfarm-produced ZIMs with *Titles* in the CMS
- We use `Name` metadata to set the ZIM filename in most scrapers.
- Many scripts depends on the filenames to maintain the central library: build the XML library, move files to appropriate folder, evict older files, generate redirects, etc.
- Offspot YAML catalog uses *Human IDs* that are derived from the filenames.

## `Name` Metadata

Format: **`{project}_{lang}_{selection}`**

| Part | Description | Example |
|------|-------------|---------|
| `project` | Project name or domain name^1 | `wikipedia`, `fr.stackoverflow.com` |
| `lang` | ISO-639-1 (2 chars) language code | `en`, `fr`, `zh`, `mul`^2 |
| `selection` | A short, slug-like string indicating the *selection* over the *project* | `all`, `top`, `football` |

- `^1`: Project names are exceptions; use domain names if unsure, or best, ask on Slack.
- `^2`: `mul` is to be used for multiple-language ZIMs. Note that the `Language` metadata lists the languages (ISO-639-3) instead of using `mul`.

## ZIM filename

Format: **`{Name}[_{flavour}]_{period}.zim`**

| Part | Description | Example |
|------|-------------|---------|
| `Name` | The `Name` metadata described above^1 | `wikipedia_fr_top`, `wikihow_th_all`, `stackoverflow.com_en_all` |
| `flavour` | Optional. One of the existing *flavour* indicating a modification of the content for size reasons | `mini`, `nopic`, `maxi` |
| `period` | A short, slug-like string indicating the *selection* over the *project* | `2019-03`, `2022-12` |

- `^1`: It doesn't need to be be the same as the `Name` metadata but requirements are the same.