# Getting Started

## Step 1: Load via Composer
Taco is easiest to load via Composer. Just add the Taco entry to your `composer.json` file, then include the Composer autoloader in your `wp-config.php` and initialize Taco in `functions.php`.

You should have the `composer.json` file one directory above your WordPress directory.

```json
{
  "require": {
    "tacowordpress/tacowordpress": "dev-master"
  }
}
```

```php
// Initialize Taco in functions.php
\Taco\Loader::init();
```
