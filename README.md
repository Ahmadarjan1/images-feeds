# images-feeds

Online package feeds for the Spider S905X3 receiver images.

| Path | Content |
|---|---|
| `openbh/6.0/gtcombo/{all,aarch64,gtcombo}` | OpenBH 6.0 feed for MACHINE=gtcombo (own build; OpenBH serves no public feed for this machine). Debug, development, source, documentation and ptest packages are left out. |
| `fix/openbh` | Fixes for the OpenBH images (installed with the normal software update). |
| `fix/openatv` | Fixes for the openATV images. |

opkg lines in an image:

```
src/gz openbh-all https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/all
src/gz openbh-aarch64 https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/aarch64
src/gz openbh-gtcombo https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/openbh/6.0/gtcombo/gtcombo
src/gz spider-fix https://raw.githubusercontent.com/Ahmadarjan1/images-feeds/main/fix/openbh
```
