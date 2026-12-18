# images-feeds

Online package feeds for the Spider S905X3 receiver images.

| Path | Content |
|---|---|
| `openbh/6.0/gtcombo/{all,aarch64,gtcombo}` | OpenBH 6.0 feed for MACHINE=gtcombo (own build; OpenBH serves no public feed for this machine). Debug, development, source, documentation and ptest packages are left out. |
| `openbh/6.0/gtcombo/fix` | Fixes for the OpenBH 6.0 gtcombo image (a feed of its own; installed with the normal software update, `enigma2-plugin-fix-*` packages show as section fix). |
| `openatv/8.0/gtcombo/fix` | Fixes for the openATV 8.0 gtcombo image. |
| `openvix/6.9/gtcombo/{all,aarch64,gtcombo}` | OpenViX 6.9 feed for MACHINE=gtcombo (own build, same rules as OpenBH: no debug, development, source, documentation and ptest packages). |
| `openvix/6.9/gtcombo/fix` | Fixes for the OpenViX 6.9 gtcombo image. |
| `openpli/develop/gtcombo/{all,aarch64,gtcombo}` | OpenPLi develop feed for MACHINE=gtcombo (own build; no debug, development, source, documentation and ptest packages). |
| `hdsatelit/0.8.0/gtcombo` | Spider extra feed for the HD Satelit 0.8.0 gtcombo image (OSCam-EMU softcam). The base packages come from the official HD Satelit feeds. |
| `beoutq-v9/1.0/wetekplay2/{all,aarch64,wetekplay2,b9s2x}` | beoutQ V9 feed for the beoutQ B9S2X (platform MACHINE=wetekplay2, own device MACHINEBUILD=b9s2x: section b9s2x), own MR-HEX-TV build (openATV 8.0.1 base): plugins and libraries. No debug, development, source, documentation and ptest packages; packages over 95 MB left out (GitHub limit). |
| `beoutq-v9/1.0/wetekplay2/fix` | Fixes for the beoutQ V9 image. |
| `beoutq-v9/1.0/wetekplay2/private` | Copy of the openATV 8.0.1 wetekplay2 private section (prebuilt third party plugins and skins, e.g. AJPanel), so the image needs no openATV server. |
| `senator/1.0/gtcombo/{all,aarch64,gtcombo,hulk}` | SENATOR feed for the SENATOR HULK (platform MACHINE=gtcombo, own device MACHINEBUILD=hulk: section hulk), own MR-HEX-TV build (openATV 8.0.1 base): plugins, libraries and channel lists. No debug, development, source, documentation and ptest packages; packages over 95 MB left out (GitHub limit). |
| `senator/1.0/gtcombo/fix` | Fixes for the SENATOR image. |
| `senator/1.0/gtcombo/private` | Copy of the openATV 8.0.1 gtcombo private section (prebuilt third party plugins and skins, e.g. AJPanel), so the image needs no openATV server. |
| `images/gtcombo.json` | Image library "Enigma 2X" (Flash Manager, OBH Image Manager, ViX Image Manager, Enigma 2X Recovery): `{category: {file: {name, link}}}`, files in the GitHub releases. |

opkg lines in an image:

```
src/gz openbh-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/all
src/gz openbh-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/aarch64
src/gz openbh-gtcombo https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/gtcombo
src/gz openbh-fix https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/fix
```

OpenPLi develop:

```
src/gz openpli-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openpli/develop/gtcombo/all
src/gz openpli-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openpli/develop/gtcombo/aarch64
src/gz openpli-gtcombo https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openpli/develop/gtcombo/gtcombo
```

OpenViX 6.9:

```
src/gz openvix-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openvix/6.9/gtcombo/all
src/gz openvix-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openvix/6.9/gtcombo/aarch64
src/gz openvix-gtcombo https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openvix/6.9/gtcombo/gtcombo
src/gz openvix-fix https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openvix/6.9/gtcombo/fix
```

beoutQ V9 (beoutQ B9S2X):

```
src/gz beoutq-v9-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/beoutq-v9/1.0/wetekplay2/all
src/gz beoutq-v9-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/beoutq-v9/1.0/wetekplay2/aarch64
src/gz beoutq-v9-wetekplay2 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/beoutq-v9/1.0/wetekplay2/wetekplay2
src/gz beoutq-v9-b9s2x https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/beoutq-v9/1.0/wetekplay2/b9s2x
src/gz beoutq-v9-private https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/beoutq-v9/1.0/wetekplay2/private
src/gz beoutq-v9-fix https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/beoutq-v9/1.0/wetekplay2/fix

src/gz senator-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/senator/1.0/gtcombo/all
src/gz senator-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/senator/1.0/gtcombo/aarch64
src/gz senator-gtcombo https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/senator/1.0/gtcombo/gtcombo
src/gz senator-hulk https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/senator/1.0/gtcombo/hulk
src/gz senator-private https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/senator/1.0/gtcombo/private
src/gz senator-fix https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/senator/1.0/gtcombo/fix
```
