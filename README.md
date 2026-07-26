# Slopbox releases

Downloads for **[Slopbox](https://slopbox.cloud)** — an open alternative to
Dropbox. Your files are encrypted on your Mac before they go anywhere; the
server, and the S3 bucket behind it, only ever see ciphertext.

<img src="icon.png" width="128" alt="Slopbox">

This repository hosts the built Mac app. The source lives separately; this
is just where the bits are published.

## Install

Download `Slopbox.app.zip` from the [latest release](../../releases/latest),
unzip it, and drag **Slopbox** to your Applications folder. Open it and it
walks you through setup: the address of your slopbox, your email, the
sign-in code we email you, and your recovery passphrase.

If you already have a slopbox, its own installer does the same thing in one
line:

```sh
curl -fsSL https://your-slopbox-host/install.sh | sh
```

The app contains the sync daemon and the `slopbox` command line tool. It
installs a login item so syncing survives reboots, and it lives in your menu
bar: ● synced, ▲ error, ◌ not running.

## Uninstall

Menu bar → **Uninstall Slopbox…**. It stops syncing, optionally forgets this
Mac's keys, and moves itself to the Trash. Your files stay where they are and
your slopbox in the cloud is untouched.

## About these builds

**These builds are not signed or notarized yet.** macOS will refuse to open
the app on first launch; right-click it and choose *Open* to get the "open
anyway" prompt. Signing is on the roadmap — until then, the honest advice is
to verify what you downloaded:

```sh
shasum -a 256 Slopbox.app.zip   # compare with the checksum in the release notes
```

Every release lists the SHA-256 of its asset. If they don't match, don't run
it.

## What the app can and can't see

The app never sees your files in the clear on the wire: content, filenames,
and folder structure are sealed on your machine with keys only you hold.
Your recovery passphrase is what brings those keys back on a new machine —
keep it somewhere safe, because nobody, including whoever runs your slopbox
server, can recover your files without it.
