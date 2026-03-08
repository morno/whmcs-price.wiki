# Localization

The plugin is fully translation-ready using the standard WordPress i18n system.

---

## Included translations

| Locale | File |
|--------|------|
| Swedish (sv_SE) | `languages/whmcs-price-sv_SE.po` / `.mo` |

---

## Adding a translation

1. Use the POT template at `languages/whmcs-price.pot` as a base.
2. Create a `.po` file named `whmcs-price-{locale}.po`, e.g. `whmcs-price-de_DE.po`.
3. Translate the strings using [Poedit](https://poedit.net/) or any compatible editor.
4. Compile to a `.mo` file.
5. Place both files in the `languages/` directory.
6. Submit a Pull Request to have it included in the plugin.

---

## Keeping translations up to date

The POT file is regenerated automatically on every push to `main` via a GitHub Actions workflow (`make-pot.yml`). The workflow uses `wp i18n make-pot` to scan all PHP and JS files for translatable strings.

If you maintain a translation, watch the repository for changes to `languages/whmcs-price.pot` to stay in sync with new strings.
