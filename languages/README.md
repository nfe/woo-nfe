# Translations

This folder does not ship with the plugin (see `.distignore`). The plugin is hosted on the WordPress.org
directory, so stores receive translations as language packs from
[translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/nfe-io-nota-fiscal-for-woocommerce/).
WordPress downloads them automatically; the plugin loads nothing from here.

| File | Purpose |
|---|---|
| `nfe-io-nota-fiscal-for-woocommerce.pot` | Source strings, generated from the code. |
| `nfe-io-nota-fiscal-for-woocommerce-pt_BR.po` | Brazilian Portuguese translation, imported into the project's Stable sub-project. |
| `nfe-io-nota-fiscal-for-woocommerce-pt_BR.mo` | Compiled `.po`, for testing a store in Portuguese before the language pack exists. |

## Updating

Regenerate the template from the code (inside wp-env, so no PHP is needed on the host):

```bash
npx wp-env run cli --env-cwd=wp-content/plugins/nfe-io-nota-fiscal-for-woocommerce \
  wp i18n make-pot . languages/nfe-io-nota-fiscal-for-woocommerce.pot \
  --exclude=vendor,node_modules,openspec,docs,nfeio-docs,bin,languages,client-php,dist,tests \
  --headers='{"Report-Msgid-Bugs-To":"https://wordpress.org/support/plugin/nfe-io-nota-fiscal-for-woocommerce"}'
```

Then merge it into the translation, translate what is new, and compile:

```bash
msgmerge --update --no-fuzzy-matching --backup=off languages/nfe-io-nota-fiscal-for-woocommerce-pt_BR.po languages/nfe-io-nota-fiscal-for-woocommerce.pot
msgattrib --no-obsolete -o languages/nfe-io-nota-fiscal-for-woocommerce-pt_BR.po languages/nfe-io-nota-fiscal-for-woocommerce-pt_BR.po
msgfmt -c --statistics -o languages/nfe-io-nota-fiscal-for-woocommerce-pt_BR.mo languages/nfe-io-nota-fiscal-for-woocommerce-pt_BR.po
```

`npx grunt checktextdomain` checks that every string uses the `nfe-io-nota-fiscal-for-woocommerce` text domain.

The `.po` here is a starting point for translate.wordpress.org, not the reference: once the language pack is
published, translations are reviewed and changed there.
