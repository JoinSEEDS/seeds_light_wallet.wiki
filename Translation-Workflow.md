# Create new keys (Developer)

1. Open `lib/l10n/app_en.arb`.
2. Add a new key. For example (and see [more examples](https://phrase.com/blog/posts/flutter-localization/#Basic_Translation_Messages)):
```
"helloWorld": "Hello, world!"
```
3. Rebuild or restart the app (to regenerate files in `.dart_tool/flutter_gen/gen_l10n/`).
4. Use the new key in code. For example:
```
final t = AppLocalizations.of(context)!;
..
title: t.helloWorld,
```
5. Push changes (to automatically update Weblate repo).

# Translate (Translator)

1. Go to https://translate.hypha.earth/projects/light-wallet/light-wallet-app/.
2. Click `Language > Translate`.
3. Translate strings.

# Merge in translations (Developer)
1. Weblate will periodically push changes to its push branch.
1. Periodically create a PR from the Weblate push branch against `master`.