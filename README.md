# .github
Default community health files

## Publish a module release

`.github/workflows/publish-release.yml` is a reusable workflow for module repositories. When a GitHub release is published, it:

1. checks that the tag matches `$this->version` in the main module file and that `.github/mktp-metadata.json` exists;
2. builds the module with the `build-module-artifact` action (production Composer dependencies, clean-up, `index.php` files);
3. attaches `<module>-<tag>.zip` to the GitHub release;
4. publishes that zip on the PrestaShop Marketplace with [`prestashop/publish-on-marketplace`](https://packagist.org/packages/prestashop/publish-on-marketplace), using the release notes as changelog. Pre-releases stop after step 3.

### Use it in a module

Add `.github/workflows/publish-release.yml` to the module:

```yaml
name: Publish release

on:
  release:
    types: [published]

jobs:
  publish:
    uses: PrestaShop/.github/.github/workflows/publish-release.yml@master
    permissions:
      contents: write
    secrets:
      MARKETPLACE_API_KEY: ${{ secrets.MARKETPLACE_API_KEY }}
```

And `.github/mktp-metadata.json`, with the module's Marketplace product:

```json
{
  "id_product": "22313",
  "technical_name": "ps_banner",
  "display_name": "Banner",
  "channel": "stable",
  "product_type": "module",
  "compatible_from": "8.2.0"
}
```

`id_product` is the module's id on the Marketplace (`https://api.addons.prestashop.com/v2/products/<module>`). `MARKETPLACE_API_KEY` is an organization secret: the repository must have access to it.

### Inputs

| Input | Default | Use |
| --- | --- | --- |
| `module_name` | repository name | Technical name of the module, when it differs from the repository name |
| `metadata_path` | `.github/mktp-metadata.json` | Path of the Marketplace metadata file |
| `makefile_rule` | | Makefile rule run before the clean-up |
| `include_hidden_files` | `false` | Keep hidden files in the zip |
| `autoindex_excluded_folders` | | Folders where no `index.php` is generated, separated by commas |
| `marketplace_dry_run` | `false` | Run the Marketplace step without uploading anything |
