# Unsigned IPA build (TrollStore, iOS 16/17)

This fork keeps the upstream Theos tweak and .deb build, and adds a GitHub Actions workflow that builds an unsigned `.ipa` with the tweak injected into a decrypted Chess.com IPA.

## Base IPA

No decrypted Chess.com IPA is bundled in this repository. The upstream release `v2.5.2` ships already-tweaked IPAs (`ChessAssistant_v2.5.2_Chess4.10.22_ios17.ipa`, `ChessAssistant_v2.5.2_Chess4.9.46_ios16.ipa`); use an **untweaked, decrypted** Chess.com IPA that matches your iOS version as the base.

Supply it one of these ways:

- Run the **Build IPA (unsigned, TrollStore)** workflow manually and pass `ipa_url` (direct link to your decrypted IPA) and `label` (`ios16` or `ios17`).
- Or save a repository variable/secret named `BASE_IPA_URL` with the direct link, then run the workflow with only `label` (and `base_ipa_source`, which describes where the IPA came from).

Every run records the base IPA app version, bundle id, minimum iOS, SHA-256 and origin in `IPA_BASE.md`, uploaded next to the IPA as a workflow artifact and attached to the release. The workflow refuses an encrypted binary (`cryptid 1`), a wrong bundle id, or an IPA that already contains `Chess.dylib`.

## Runner label

Both workflows default to `macos-latest` (arm64). If that pool reports "The job was not acquired by Runner of type hosted", dispatch with `runner = macos-15-intel` (the workflows accept an optional `runner` input).

## What the workflow does

1. Downloads and validates the base IPA.
2. Clones Stockfish `sf_18`, fetches the NNUE nets and cross-compiles `libstockfish.a` for iOS arm64 (same as upstream).
3. Downloads `maia3_5m.mlpackage.zip` from the upstream `maia-model` release and verifies SHA-256 `2bcb6da75fad98af225bdb178c8aebe40da592394f52b48f2be63b03273a8053` (forks do not inherit releases).
4. Sets up Theos without Homebrew: clones `theos/theos` and `theos/sdks`, builds GNU make 4.4.1 from source, and uses the `ldid` bundled with cyan.
5. Runs `make package FINALPACKAGE=1`.
6. Injects the `.deb` and the Maia model folder with `cyan` (pyzule-rw, an Azule-equivalent IPA patcher): `cyan -i base.ipa -o OUT -u -w -e -f chess-assistant.deb maia3_5m.mlpackage -n Chess --overwrite`.
7. Verifies the output IPA layout, then uploads it as a workflow artifact and attaches it to the release.

Expected in-app paths:

- `Payload/Chess.app/Frameworks/Chess.dylib` - tweak with statically linked Stockfish and embedded Maia sections (`__maia_mfst`, `__maia_model`, `__maia_wghts`)
- `Payload/Chess.app/Frameworks/CydiaSubstrate.framework` - hooking library injected by cyan
- `Payload/Chess.app/maia3_5m.mlpackage/` - Maia 3 CoreML model (the tweak also reads it from the bundle resource path; embedded copy is the fallback)
- Main executable gets a weak load command for `@rpath/Chess.dylib`

## Install with TrollStore (iOS 16/17)

1. Install TrollStore on the device. iOS 16 uses TrollStore's standard installers; iOS 17.0.x uses TrollRestore.
2. Get the unsigned IPA from the workflow run artifact or the release page.
3. Open the IPA in TrollStore (share sheet or TrollStore's plus button) and install it.
4. If a Chess.com copy is already installed, remove it first so TrollStore replaces the app.
5. Open Chess.com, start a game, then tap the floating pawn button.

## Fair play

Using this assistant on Chess.com breaks the fair-play policy and can get your account banned. Use it only on your own account.

## License

The upstream tweak links Stockfish (GPL v3), so this fork stays public and follows GPL v3 where applicable. Keep this repository public when you distribute builds.
