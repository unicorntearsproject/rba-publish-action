[rba-publish-action](../README.md) › Vendor

# Vendored code

| Path | What | Source | Pinned by |
| --- | --- | --- | --- |
| `software-kit/` | The page kit for `software.rustybucket.ai` (`render.py`, CSS, fonts, icons, the nav bar, the footer's X and GitHub links, the site switch and the Crisp theme and nav by hostname, the grouped menus and the theme toggle, with its first-party scripts `site.js`, `nav.js` and `theme.js`, each product's source link, licences; display data for Rusty Wave, U-Stu Video Editor, Unicorn Cloak and Slipway), by RBA Web Site, which owns it | RBA Web Site's `software-kit/` at `1f469f7` (28 files; manifest at website-primary `d8ac931`) | `software-kit.sha256`, Web Site's generated vendoring manifest |

Never edit these files. Changes come as a new kit commit from RBA Web Site.
They are re-vendored, re-verified (`cd vendor && sha256sum -c software-kit.sha256`)
and approved with the publish set. `render_site` refuses to run a kit that
doesn't match the manifest. The fonts are under the SIL Open Font License,
with the licence texts beside them in `software-kit/assets/`.

**Related:** [Catalog](../docs/catalog.md) · [README](../README.md)
