# Head Trimmer

A customizable WordPress plugin to selectively remove automatically generated elements from the `<HEAD>` section of your site.

WordPress automatically adds a variety of tags, links, and scripts to the `<HEAD>` element that many sites don't need. Some expose version information that can be leveraged by attackers. Others add unnecessary overhead that slows page load times. Head Trimmer gives you a simple settings screen to remove them selectively, without editing theme files or writing custom code.

## Requirements

- WordPress 5.9 or higher
- PHP 7.4 or higher
- Tested up to WordPress 7.0

## Installation

1. Install Head Trimmer through the WordPress.org plugin repository, or upload the `.zip` file via **Admin → Plugins → Add New**.
2. Activate the plugin on the **Admin → Plugins** screen.
3. Adjust settings on the **Admin → Settings → Head Trimmer** screen.
4. Verify results by viewing your site source in a browser.

## Removal Options

All settings are opt-in. Nothing is removed until you enable it on the settings screen.

- WordPress version number (generator meta tag and script/style URL parameters)
- Shortlink and shortlink HTTP response header
- Canonical link
- Relational links for adjacent posts
- RSS feed links
- Really Simple Discovery link (`rsd_link`)
- Windows Live Writer manifest link (`wlwmanifest_link`)
- oEmbed discovery links
- REST API link and response header
- Emoji support scripts and styles
- Global styles and SVG filters (duotone)
- Gutenberg block CSS styles (or set `should_load_separate_core_block_assets` to load only when needed)
- Classic theme CSS styles
- DNS prefetch for `//s.w.org` and Google Fonts
- jQuery
- JavaScript import map (WordPress 6.5+)
- Interactivity API (WordPress 6.5+)
- Image auto sizes styles (WordPress 6.7+)
- Speculation rules (WordPress 6.8+)
- Comment reply script (front end only, loads only where needed)
