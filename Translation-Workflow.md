# Create new keys (Developer)

1. Open `$project/lib/l10n/app_en.arb`.
2. Add a new key. For example:
```
"helloWorld": "Hello, world!"
```
3. Rebuild or restart the app (to regenerate files in `$project/.dart_tool/flutter_gen/gen_l10n/`).
4. Use the new key in code. For example:
```
final t = AppLocalizations.of(context)!;
..
title: t.helloWorld,
```
5. Push changes (to automatically update WebLate repo).

# Translate (Translator)

1. Go to https://translate.hypha.earth/projects/light-wallet/light-wallet-app/.
2. Click `Language > Translate`.
3. Translate strings.

# Merge in translations (Developer)
1. Create a PR from the WebLate push branch against `master`.