# Developer

1. Open `$project/lib/l10n/app_en.arb`.
2. Add a new key. For example:
```
"helloWorld": "Hello, world!"
```
3. Rebuild or restart the app to regenerate files in `$project/.dart_tool/flutter_gen/gen_l10n/`.
4. Use the new key in code. For example:
```
final t = AppLocalizations.of(context)!;
..
title: t.helloWorld,
```