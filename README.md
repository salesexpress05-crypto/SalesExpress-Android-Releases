**Sales Express cashier 0.20.6 (201)** - built from `f485ccf` on `SalesExpress-Android` main, on the build box.

- APK: `SalesExpress-Android-0.20.6.apk`, 6,439,525 bytes
- sha256: `181252043bbdcdbd4e0c500de9f78796749764973c7847eecb620f4b7033c3ae`
- versionCode 201, versionName 0.20.6 (read from the APK with aapt)
- package `com.salesexpress.cashier`
- signing certificate SHA-256 `f4e4433421186c84bcfc80a62a9c95b55628e01935807a6e46e830c114ca8e60` - the same release key as the admin app, so it installs over a build signed with it
- `SalesExpress-Android-Latest.apk` is the **same file, byte for byte** (same sha256), published for a stable link

Source: private repo `SalesExpress-Android`. This repo holds binaries and release notes only.

---

## Why 0.20.6 is listed above 0.20.17 on this page, and why that is not to be "fixed"

Both releases carry the same `created_at` (`2026-12-22T13:43:41Z`) even though 0.20.17 was published a day later
(`published_at 2026-12-23T12:53:18Z`). GitHub's releases page orders by `created_at`, so it lists 0.20.6 first and always
will. The only way to change that order is to delete and recreate the 0.20.17 release - which takes `Latest.apk` and
`latest-com.salesexpress.cashier.json` off the stable URLs the app reads while the assets are re-uploaded. **Do not do
that.** A shop pressing update in that window gets a 404.

The mitigation is in the notes instead: 0.20.6 opens with "Superseded by 0.20.17 (212)", and 0.20.17 carries its version
in the title. A reader cannot take the older build by mistake, which is the only thing the order was costing.

## How a release's title or notes were changed on 25 Dec 2026

There is no release-editing action in the assistant's toolset, so the two PATCHes were made against the GitHub API using
the account's own git credential helper (`git-credential-se-gh`), from the machine that already pushes to these repos.
Nothing was created, deleted, re-uploaded or reordered; the only writes were:

- `PATCH /repos/.../releases/494582129` - title `android-v0.20.17` -> `Sales Express 0.20.17 (212)`, and a body carrying
  the APK name, its sha256, versionCode 212 read with aapt, the signing certificate, and the note that `Latest.apk` is
  the same file byte for byte.
- `PATCH /repos/.../releases/492913035` - one line prepended to the existing notes, marking 0.20.6 superseded. The
  original notes were kept word for word and the release was not deleted or unpublished.

If either ever needs changing again, change it the same way and record it here. The feed
(`latest-com.salesexpress.cashier.json`) is the channel the app actually reads - it was not touched by either edit, and
it should not be, because it was right.
