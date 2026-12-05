# images-feeds

Online package feeds for the Spider S905X3 receiver images.

| Path | Content |
|---|---|
| `openbh/6.0/gtcombo/{all,aarch64,gtcombo}` | OpenBH 6.0 feed for MACHINE=gtcombo (own build; OpenBH serves no public feed for this machine). Debug, development, source, documentation and ptest packages are left out. |
| `openbh/6.0/gtcombo/fix` | Fixes for the OpenBH 6.0 gtcombo image (a feed of its own; installed with the normal software update, `enigma2-plugin-fix-*` packages show as section fix). |
| `openatv/8.0/gtcombo/fix` | Fixes for the openATV 8.0 gtcombo image. |
| `images/gtcombo.json` | Image library "Enigma 2X" (Flash Manager, OBH Image Manager, Enigma 2X Recovery): `{category: {file: {name, link}}}`, files in the GitHub releases. |

opkg lines in an image:

```
src/gz openbh-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/all
src/gz openbh-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/aarch64
src/gz openbh-gtcombo https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/gtcombo
src/gz openbh-fix https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/fix
```
