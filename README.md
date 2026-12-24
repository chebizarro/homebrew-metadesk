# Homebrew tap for Metadesk

[Metadesk](https://github.com/chebizarro/metadesk) is a remote desktop for
people and agents, built on Nostr signalling and a FIPS mesh.

```sh
brew install --cask chebizarro/metadesk/metadesk
```

The cask installs the Apple-silicon pre-release: both apps, plus
`metadesk-host` and `metadesk-client` on your PATH. It needs macOS 13 or newer.

The current builds are ad-hoc signed, not Developer ID signed or notarized, so
Gatekeeper may block each app on first launch. See the
[cask notes](https://github.com/chebizarro/metadesk/blob/master/packaging/homebrew/README.md)
for first launch, permissions and updates.

The cask file is rendered by the Metadesk release workflow from the exact DMG
it checksums. Report problems in the
[Metadesk issue tracker](https://github.com/chebizarro/metadesk/issues).
