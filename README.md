# CommerceHook Homebrew tap

Installs the [commercehook CLI](https://commercehook.app/cli/): inspect,
tail and replay webhook deliveries from your terminal, and stream them
into the handler on your machine with `commercehook listen`.

```bash
brew install commercehook/tap/commercehook
```

The formula installs a standalone binary, so Node is not required.
Upgrades arrive the usual way:

```bash
brew upgrade commercehook
```

Prefer npm? `npm install -g commercehook` installs the same CLI as a
7 kB package.

## About this repository

The formula and the release binaries here are published by CI from the
[CommerceHook repository](https://github.com/AndrewBarber/commercehook)
whenever a CLI version is tagged. Nothing in this repo is edited by
hand, so issues belong on the main repository (or email
<help@commercehook.app>).

Docs: <https://commercehook.app/docs/cli/>
