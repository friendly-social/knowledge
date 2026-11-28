# Changelog

Current version: `2026.4.1`

See [news](../news/README.md#Naming) for the first two numbers. Third number
is a patch version.

## 2026.4.1: Rich Text

This update broke many things and here is a complete list of broken stuff you need to watch out for.

Instead of `text: string` for commumity posts we now use `Rich { markdown: string; entities: RichEntity[] }`.

We embed custom entities in markdown using 2 possible syntaxes:

- `![](friendly://entity?id=X)`
- `<friendly.entity id="X"></friendly.entity>`

Each has it's own markdown quirks.

This means that post-related endpoints were broken unfortunately. Specifically:

- `POST /community/`
- `POST /community/{id}/edit`
- `GET /community/details`
- `GET /community/list`

For the current implementations of these endpoints resort to [this](https://git.getfriend.ly/kotlin-sdk/commit/?id=51d1ade56ae6bc36a5144e013d1459a76acd3b3e) Kotlin SDK commit. If you use clunkers, it's gonna be enough for them. If you don't feel free to reach me personally and I will be glad to help!

For @demndevel, you can specifically check how `communityExample.kt` looks like now, it has both new usecase with Rich, and old usecases adapted to the new types.

## 2026.1.3: Persist friend token

Now when `/friends/generate` is called, it will return previously saved friend token if it was not yet used. To force token regeneration a new `/friends/generate/force` endpoint was introduced with the same parameters.

## 2026.1.2: Added email in user details

If any endpoint returns your own model and you have set your email, then it will
contain it as a part of response.

## 2026.1.1: Switching Releases Schema

No changes on backend side.

## 2026.4: Real Email Service

- Changed endpoints:
    - [/auth/email](auth-email.md)
        - Added `X-Locale` header
    - [/email/link](email-link.md)
        - Added `X-Locale` header

## 2026.3: Email Auth

- New endpoints:
    - [/auth/email](auth-email.md)
    - [/auth/login](auth-login.md)

## 2026.2: Email Linking

- New endpoints:
    - [/email/link](email-link.md)
    - [/email/confirm](email-confirm.md)
    - [/email/unlink](email-unlink.md)
- `nickname`, `description`, `socialLink`, `interest` now cannot be blank
    - They can be `null`, but they can't be a whitespace-only string.

## 2026.1: User Editing

- New endpoint: [/users/edit](users-edit.md)
- Restricted max amount of interests from unlimited to `100`
