=== Chinese to English Slug Converter ===
Contributors: Ivan Lin
Tags: chinese, english, slug, translation, permalink
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.3.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Automatically converts Chinese post titles to English slugs using Google Translate API.

== Description ==

Chinese to English Slug Converter is a WordPress plugin that automatically converts Chinese post titles into English slugs. It uses the Google Cloud Translation API to provide accurate translations and creates clean, SEO-friendly URLs for your content.

Looking for a full site toolkit? The same slug translation logic is also bundled in Omni Webmaster & SEO Suite: https://github.com/ivanusto/omni-webmaster-seo-suite

= Key Features =

* Automatic translation of Chinese titles to English slugs
* Post ID appended to slug on updates; WordPress core guarantees uniqueness for new posts
* Translation results cached for 7 days to reduce API usage
* Configurable maximum slug length
* Clean and SEO-friendly URL structure
* Easy-to-use settings interface
* API connection testing tool
* Support for both Traditional and Simplified Chinese

= Requirements =

* WordPress 6.0 or higher
* PHP 7.4 or higher
* Google Cloud Platform account
* Google Cloud Translation API key

= How to Use =

1. Install and activate the plugin
2. Go to Settings > Chinese to English Slug
3. Enter your Google Cloud Translation API key
4. Set your preferred maximum slug length
5. Test your API connection using the test button
6. Start creating posts with Chinese titles - slugs will be automatically converted

= Getting a Google Cloud Translation API Key =

1. Go to Google Cloud Console
2. Create a new project or select an existing one
3. Enable the Cloud Translation API
4. Create credentials (API key)
5. Set usage restrictions for your API key
6. Copy the API key to your plugin settings

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/chinese-to-english-slug` directory, or install the plugin through the WordPress plugins screen directly
2. Activate the plugin through the 'Plugins' screen in WordPress
3. Go to Settings > Chinese to English Slug to configure the plugin
4. Enter your Google Cloud Translation API key
5. Configure your preferred maximum slug length

== Frequently Asked Questions ==

= Does this plugin require an API key? =

Yes, you need a Google Cloud Translation API key to use this plugin. The API key is required to translate Chinese text to English.

= Is there a limit to how many translations I can do? =

The number of translations you can perform depends on your Google Cloud Platform account quota. The free tier includes a generous monthly allowance, but you may need to upgrade for high-volume sites.

= What happens if the translation fails? =

If the translation fails for any reason, the plugin will fall back to WordPress's default slug generation behavior.

= Can I modify an automatically generated slug? =

Yes, you can edit the slug manually after it's generated, just like any other WordPress post slug.

= Does this work with custom post types? =

Yes, the plugin works with all post types that use slugs in WordPress.

== Screenshots ==

1. Plugin settings page
2. API key configuration
3. Example of translated slug

== Changelog ==

= 1.3.1 =
* Fix: a title translated to "random" no longer takes the WordPress 7.2 random post base (/random/), which would drop that rewrite rule for the whole site; the slug becomes "random-2" instead
* Tested up to WordPress 7.2
* Fix: the readme declares the same license as the plugin and LICENSE file (GPLv2 or later)
* Remove the duplicate "Tested up to" line from the plugin header; the readme is the only source

= 1.3.0 =
* Improve: generated slugs no longer append the post ID (e.g. -13663); uniqueness is delegated to WordPress core, which only adds a numeric suffix on an actual collision. Existing slugs are not modified.
* Improve: the full configured maximum length is now usable for the slug itself (previously 12 characters were reserved for the ID suffix, leaving only 18 of the default 30)
* Improve: truncation cuts at whole-word boundaries without discarding a word that fit exactly, and trims trailing function words (of, and, the, ...) so slugs end on a meaningful word

= 1.2.2 =
* Fix: settings page and slug translation were completely disabled in 1.2.1: the duplicate-class guard always triggered due to PHP compile-time class binding; the class declaration is now conditionally wrapped instead
* Fix: remove "Domain Path" header pointing to a folder not shipped in the release package

= 1.2.1 =
* Fix: guard against duplicate class declaration when two copies of the plugin are installed side by side
* Fix: bump "Tested up to" to WordPress 7.0
* Dev: ship a proper distribution zip (top-level folder zh-to-en-slug) as a release asset

= 1.2.0 =
* Fix: request plain-text translations (format=text) so HTML entities no longer leak into slugs
* Fix: prevent empty slugs when max length is set too low (clamped to 20-200 with a hard floor)
* Fix: PHP notice when saved options were missing a key (defaults now merged via wp_parse_args)
* Improve: widen Chinese detection to cover CJK Extension A and the full basic CJK block
* Performance: cache translation results in transients for 7 days to reduce API calls
* Performance: lower API timeout from 15s to 8s so saving never hangs on a slow API
* Security: add capability check to the API test AJAX endpoint
* Security: API key field now uses a password input
* Add: uninstall.php cleans up options and cached translations on plugin removal
* Add: cts_allowed_statuses filter; scheduled, pending, and private posts are now processed too
* Dev: modernize register_setting to the args-array signature

= 1.1.0 =
* Append post ID to generated slug to guarantee uniqueness across posts
* Refactor internal API call logic to eliminate code duplication
* Fix admin script version to match plugin version
* Improve JavaScript i18n: pass status strings through wp_localize_script
* Security: use .text() instead of .html() when displaying API test results

= 1.0.0 =
* Initial release

== Privacy Policy ==

This plugin sends post titles to Google Cloud Translation API for translation. Please ensure this complies with your privacy policy and data protection requirements.

The following data is sent to Google's servers:
* Post titles for translation
* Your API credentials

No personal data is stored or tracked by this plugin.

For more information about Google's privacy policy, visit: https://cloud.google.com/privacy

== Credits ==

* Developed by [Ivan Lin]
* Uses Google Cloud Translation API
