=== HDWebmobile OTP Login ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: otp, passwordless login, one time password, email login, magic code
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.6
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers log in with a one-time code sent by email instead of a password. A session is only created after the code has been verified.

== Description ==

HDWebmobile OTP Login adds a "Log in with a one-time code" option next to the normal password login on your My Account page. A customer enters their email, receives a 6-digit code, and enters it to log in -- creating an account automatically if they don't have one yet. It's an addition to the existing password login, not a replacement.

= What makes it different =
* **No SMS gateway, API key or third-party service.** Codes are sent with WordPress's own email, so no customer data leaves your site and there is nothing extra to pay for or sign up to.
* **Built for WooCommerce's My Account login.** It adds a one-time-code option next to the normal password login instead of replacing it, so existing customers keep logging in the way they always have.
* **Security first.** A login session can only be created after the code has been verified -- the exact step a weak OTP login gets wrong (see below).
* **Free, with every feature included.** There is no paid tier or upgrade.

= Technical & Security Highlights =
* **Login only after a correct code.** A customer is logged in only after the code they received has been verified.
* **Codes never stored in readable form.** Only a secure fingerprint of each code is saved.
* **Short-lived, single-use codes.** Each code works once, expires after 10 minutes and locks after 5 wrong attempts. Requesting a new code cancels the old one.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Key Features =
* "Log in with a one-time code" option alongside the normal password login on My Account
* Automatically creates an account for a new email after the code is verified
* Single-use, time-limited, attempt-limited codes -- no external SMS/OTP service required, works entirely over email
* Simple enable/disable toggle under WooCommerce > HDWebmobile > OTP Login

= Scope & Limitations =
* Email-based codes only in this version -- no SMS/phone verification
* Does not replace or remove the existing password login; it's offered as an alternative

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-otp-login/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-otp-login/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-otp-login` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. That's it -- the "Log in with a one-time code" option appears automatically on your My Account login page.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Sign-in happens on the My Account login form, separate from the Cart and Checkout, so it works with either.

= Will it work with my theme? =
The code form is added to WooCommerce's My Account login form, which every WooCommerce-compatible theme supports.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Customer requests a code =
On the My Account login page, a customer clicks "Log in with a one-time code", enters their email, and clicks "Send code".

= 2. Customer receives and enters the code =
A 6-digit code arrives by email. The customer enters it and clicks "Verify and log in" -- they're logged in immediately (or a new account is created for them if they didn't have one).

= 3. Turn it off if you don't need it =
Under WooCommerce > HDWebmobile > OTP Login, uncheck "Enable OTP login" to hide the option and disable the feature entirely.

== Screenshots ==

1. The "Log in with a one-time code" link on the My Account login page.
2. The email-entry and code-entry steps.
3. The OTP Login settings under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.6 =
* Security: accounts that manage the site or shop must now sign in with their password, not an emailed code. Please update.

= 1.0.5 =
* Security: stronger limits on login code requests and attempts. Please update.

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: passwordless email OTP login and signup, hashed single-use time-limited attempt-limited codes, enable/disable setting.

== Upgrade Notice ==

= 1.0.6 =
Security: accounts that manage the site or shop must now sign in with their password, not an emailed code. Please update.

= 1.0.5 =
Security: stronger limits on login code requests and attempts. Please update.
