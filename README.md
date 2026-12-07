# Nebula Theme starter template photos

The photos used by the Nebula Theme Pro starter templates. They are not shipped inside the Pro plugin zip: when someone imports a template, the plugin downloads only that template's photos from

```
https://raw.githubusercontent.com/R-T-S-L/Nebula-Starter-Photos/main/images/NAME.webp
```

and adds them to the site's Media Library.

This folder is the source copy (it lives in the Nebula-Theme repo, at `starter-photos/`). The public `R-T-S-L/Nebula-Starter-Photos` repo must hold the same `images/` folder, so after adding or changing photos here, copy them there too.

## Moving the photos somewhere else

Upload the `images/` folder anywhere that serves files over HTTPS, then either:

- change `PHOTO_URL` in `nebula-theme-pro/modules/starter-templates/class-starter-templates.php`, or
- define `NBTP_STARTER_PHOTOS_URL` in `wp-config.php`, or
- use the `nbtp/starter_templates/photo_url` filter.

The address must end with the folder that contains the `.webp` files.

## Adding photos for a new template

1. Convert to WebP, at most 1280 px on the long side (quality 68 is what the current photos use).
2. Give each file a short descriptive name: lowercase letters, numbers and hyphens only.
3. Add alt text for it in `Starter_Blocks::alt()` (`nebula-theme-pro/includes/class-starter-blocks.php`), or for the full-site templates in `nebula-theme-pro/modules/starter-templates/alt-full-sites.php`.
4. Add it to `CREDITS.md`.

Template previews on the Starter Templates screen (`images/previews/` inside the plugin) are small and stay in the plugin.

Licences and sources: see `CREDITS.md`.
