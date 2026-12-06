=== Infendo IDX & MLS Core Lite ===
Contributors: infendo
Tags: idx, mls, real estate, reso odata, listings
Requires at least: 6.6
Tested up to: 7.1
Requires PHP: 8.2
Stable tag: 1.0.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Render live MLS listings natively in your WordPress DOM with zero iframes via RESO Web API (OData), Bridge Data Output, or SimplyRETS.

== Description ==

**Infendo IDX & MLS Core Lite** renders live MLS property listings directly inside your WordPress DOM—with **zero third-party iframes**, clean SEO-friendly HTML, and transient response caching.

### Included in Lite (Free)
* **1 Live MLS Feed Connection:** Connect directly to **RESO Web API (OData)**, **Bridge Data Output**, or **SimplyRETS** using your own endpoint URL and Bearer token.
* **Native DOM Shortcode:** Embed listings on any page or post with `[infendo_idx view="grid" limit="12"]` or `[infendo_idx view="list"]`.
* **Built-In Transient Caching:** Automatically caches MLS API responses for 15 minutes to keep page loads fast.
* **Light & Dark Theme Ready:** Clean card markup that adapts to modern WordPress light and dark color schemes.

### Upgrade to IDX & MLS Core Pro (studio.infendo.com/idx/)
Need full multi-feed MLS search, interactive maps, and custom Gutenberg blocks? **IDX & MLS Core Pro** adds:
* **7 Property Display Modes:** Map + Grid Split, Photo Gallery, Property Grid, Detailed List, Interactive Map, Featured Carousel, and Compact Table.
* **Native Listing Details Pages:** Dedicated SEO-friendly listing pages with multi-photo lightbox galleries, property specs, and lead-capture forms.
* **Custom Gutenberg Block (`infendo-idx/listings`):** Configure feeds, view modes, filters, sorting, and card templates visually in the WordPress Block Editor.
* **Visual Feed Field Mapper:** Point-and-click JSON/OData path mapper for custom MLS boards and fields.
* **Meta / Facebook Dynamic Catalogs:** Real-time Home Listings CSV/XML feeds.

### Optional Done-For-You MLS Setup
MLS board credentials and OData field mappings can be tricky. An optional **$299 one-time Done-For-You MLS Feed Setup** service is available at [studio.infendo.com/idx/](https://studio.infendo.com/idx/).

== External Services ==

Unless explicitly configured by the site administrator, this Lite edition operates 100% locally inside your WordPress installation and does not transmit visitor or site data to external third-party servers. When configured, it connects only to the MLS API endpoint (RESO Web API OData, Bridge Data Output, or SimplyRETS) entered by the site administrator in WP Admin.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/` or install the ZIP via Plugins -> Add New -> Upload Plugin.
2. Activate the plugin through the Plugins screen in WordPress.
3. Open **WP Admin -> IDX & MLS Lite**, choose your Feed Provider, paste your MLS API Endpoint URL and Bearer Token, and save.
4. Add `[infendo_idx view="grid" limit="12"]` or `[infendo_idx view="list"]` to any page.

== Frequently Asked Questions ==

= Does this use iframes? =
No. Listings render directly inside your WordPress DOM for clean SEO indexing and theme styling.

= Does it support Light and Dark Mode? =
Yes. The Pro display templates and listing details pages support both Light Mode and Dark Mode out of the box (as shown in the screenshots).

= Can I hire your team to connect my MLS board? =
Yes. We offer an optional $299 one-time Done-For-You MLS Feed Setup service at https://studio.infendo.com/idx/.

== Screenshots ==

1. Map + Grid Split view (Dark Mode — Pro layout showcase).
2. Photo Gallery view (Light Mode — Pro layout showcase).
3. Property Grid view (Dark Mode — Pro layout showcase).
4. Detailed List view (Light Mode — Pro layout showcase).
5. Interactive Map view (Dark Mode — Pro layout showcase).
6. Featured Carousel view (Light Mode — Pro layout showcase).
7. Compact Table comparison view (Dark Mode — Pro layout showcase).
8. Listing Details page with multi-photo gallery (Light Mode — Pro layout showcase).
9. Listing Details page with multi-photo gallery (Dark Mode — Pro layout showcase).
10. Map + Grid Split view (Light Mode — Pro layout showcase).

== Changelog ==

= 1.0.1 =
* Expanded WordPress.org plugin description and added Light & Dark Mode showcase screenshots.

= 1.0.0 =
* Initial public release on WordPress.org.
