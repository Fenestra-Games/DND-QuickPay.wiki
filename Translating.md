# Translating

All text in DND QuickPay (windows, buttons, settings, chat cards, and messages) comes from one file, `lang/en.json`. Adding a language does not need any code changes.

## Add a language

1. Copy `lang/en.json` to `lang/<code>.json`, using the language code Foundry uses (for example `fr`, `de`, `es`, `pt-BR`).
2. Translate the **values** (the text on the right). Leave the **keys** (the text on the left, such as `QUICKPAY.send.pays`) exactly as they are.
3. Keep every `{placeholder}` in the text, for example `{amount}` or `{name}`. They are replaced with real values, and you can move them to suit your language.
4. Add the language to `languages` in `module.json`:

```json
"languages": [
  { "lang": "en", "name": "English", "path": "lang/en.json" },
  { "lang": "fr", "name": "Français", "path": "lang/fr.json" }
]
```

5. Choose the language in Foundry's core settings and reload.

A string missing from your file falls back to English, so a partial translation is fine.

> [!NOTE]
> A few strings contain simple HTML such as `<em>` or `<strong>`. Keep those tags.

## Contributing a translation

Open a pull request or an issue at https://github.com/Thriceisalways/DND-QuickPay with your `lang/<code>.json`.

> [!IMPORTANT]
> Would you like to assist with localising this module for another language?
> reach out to us by email support@fenestra.gripe or on Discord.
