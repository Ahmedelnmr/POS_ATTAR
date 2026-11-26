# POS Attar (نقطة بيع العطار)

A point-of-sale system for an attar (perfume and spice) shop, packaged as a Windows desktop app. It runs a PHP web app inside an embedded Chromium (CEF) shell, so it works offline on a shop computer.

## What's inside

- `www/`: the PHP application.
- `php/`: bundled PHP runtime.
- `cli_migrate.php`: database migration script.
- The Windows launcher and Chromium runtime files.

## Run

On Windows, run the launcher executable from the repository root. To run the migrations from a terminal, use the bundled PHP:

```bash
php\php.exe cli_migrate.php
```

## Note

The repository also contains runtime files (`debug.log`, `webcache/`, `settings.json`) that should be removed and added to `.gitignore`.

## Author

Ahmed Elnmr, https://github.com/Ahmedelnmr
