# Cashly avatars

The 220 profile illustrations, besides the initials and the symbols (200 in 9 sections and 20 in the Gold section, exclusive to Cashly Pro), come from the [ipaslogo.com](https://ipaslogo.com) library, made with the `ip-as-logo` skill (s1dashu/ip-as-logo-skill, MIT). The site declares the images free to download and use commercially; the credit is on the About screen.

- `select_ipaslogo.py [catálogo]`: picks 200 animals in 9 sections (Cats, Dogs, Forest, Farm, Ocean, Birds, Jungle, Tiny Friends, Fantasy) from the site's catalog (`ipaslogo-catalog.json`, the public list the site loads), downloads the 512 px webp version to `downloaded/` (outside git) and writes `manifest.json` with the source of each image.
- `import.py [tamanho] [--allow-missing]`: converts to JPEG at 360 px, quality 85 (the background is solid and the app crops the circle), and rebuilds the `CashlyResource/Assets/Media.xcassets/Avatars` catalog with `avatar-<seção>-<nn>`.

`manifest.json` is the source of truth for the sections and the ids the app uses.
- `select_gold.py [catálogo]`: adds to `manifest.json` the Cashly Pro exclusive section (`gold`, 20 golden animals picked by look, fixed list in the script) and downloads the missing images. To import only this section without regenerating the others, convert the `gold` entries the way `import.py` does.
