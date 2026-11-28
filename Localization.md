# Localization

The plugin is translation-ready using the standard WordPress i18n system, including the block editor sidebars.

---

## Translations on WordPress.org

Translations are managed on [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/whmcs-price/). WordPress downloads them automatically for your site language, so most sites need to do nothing.

To help translate, log in to WordPress.org, open the project, choose your language and suggest translations. Once a language reaches 90 % and is approved, it ships to every site in that language.

A Swedish translation (`sv_SE`) is also included in the plugin's `languages/` folder.

---

## Translating your own texts

The **Fallback Price** and **Promo Text** you type in the settings are your own content, not plugin strings. With WPML or Polylang they can be translated per language, see [Multilingual](Multilingual#translating-your-own-texts).

---

## Currency is not the language

Prices are shown exactly as WHMCS formats them for its currency. The plugin doesn't reformat numbers per language. To show another currency per language, see [Multilingual](Multilingual).

---

## For translators and developers

- The template is `languages/whmcs-price.pot`. A GitHub Actions workflow regenerates it on every push to `main` with `wp i18n make-pot`, scanning PHP and JavaScript files.
- Block editor strings are loaded with `wp_set_script_translations()`.
- To contribute a translation file directly, create `whmcs-price-{locale}.po` from the POT file (for example with [Poedit](https://poedit.net/)), compile the `.mo` and open a Pull Request. Translating on translate.wordpress.org is preferred.
