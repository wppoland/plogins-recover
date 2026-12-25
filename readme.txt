=== Recover - Abandoned Cart for WooCommerce ===
Contributors: motylanogha
Tags: abandoned cart, cart abandonment, cart recovery, woocommerce abandoned cart, abandoned carts
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 1.4.6
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Win back abandoned carts: a reminder email with the products and a one-click link back to checkout, sent automatically after the shopper leaves.

== Description ==

Recover captures WooCommerce carts that shoppers leave behind and emails them a secure, one-click link that puts every item straight back into their cart so they can finish checking out. It runs entirely on your own site: no third-party service, no data leaves your store.

Because everything happens on your own server, you can read exactly what it does. The full source lives at [github.com/wppoland/plogins-recover](https://github.com/wppoland/plogins-recover), which is also where to file a bug or request a feature.

**How it works**

1. As soon as a shopper has items in the cart, Recover saves a private snapshot of that cart.
2. The customer email is captured early, automatically for logged-in customers, and (with consent) from the checkout email field for guests.
3. If checkout is not completed within a window you choose, the cart is marked **abandoned**.
4. On the next scheduled run, Recover emails a recovery message containing a secure, tokenised restore link.
5. One click on that link repopulates the cart and sends the shopper back to checkout. Recovered carts are tracked separately so you can see your recovery rate.

**A few things worth knowing**

Emails go out through your own WordPress mailer (`wp_mail`), and cart data lives in a single custom table (`{prefix}_recover_carts`) in your database. Nothing is sent to an external service.

Guest email capture only happens after the shopper ticks a consent checkbox, and you can edit the wording or turn the requirement off. Restore links carry an unguessable 64-character random token and nothing else: no customer id, no email in the URL. From the carts screen you can wipe every stored cart for a single email address in one click.

On the implementation side, all output is escaped and all input sanitised, every admin form and AJAX request is nonce-checked, and the admin pages need the `manage_woocommerce` capability. Early email capture uses a small vanilla-JavaScript snippet (no jQuery) loaded in the footer; the recovery worker runs every 10 minutes through Action Scheduler (hourly WP-Cron without it) and is idempotent, so a re-run never sends a second email for the same cart. Deleting the plugin drops its table, removes its two options, and clears the scheduled task.

**Features**

* Automatic cart snapshots whenever the cart changes
* Early email capture for logged-in customers and (consent-gated) guests
* Configurable abandonment window and email delay
* Secure, tokenised one-click restore link that repopulates the cart
* Recovery email sent on a schedule (Action Scheduler, WP-Cron as the fallback) via `wp_mail`
* Abandoned / recovered / pending cart list with a recovery-rate summary
* Customisable email subject, heading, body and button text
* Optional match with your WooCommerce emails: colours and header image from WooCommerce > Settings > Emails
* GDPR-friendly consent checkbox and one-click per-email data wipe
* Can read a consent checkbox another plugin already shows at checkout, instead of drawing its own
* Stored carts deleted a set number of days after their last change (90 by default on a new install, off on a shop updated without a period set; 0 keeps them)
* Compatible with WooCommerce HPOS (Custom Order Tables) and Cart/Checkout Blocks

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Recover Pro ==

Recover Pro is a separate paid plugin that extends Recover.

Included in Recover:

* Automatic snapshots
* Early email capture
* Configurable timing and reminder count
* Tokenised restore link
* Cron-driven emails

Recover Pro adds:

* Per-step sequence control
* Discount codes
* Conversion analytics

The free edition is not a trial and its features stay available without a time limit.

* **Recover Pro** - [plogins.com/plogins-recover-pro/](https://plogins.com/plogins-recover-pro/)
* **Compare editions and pricing** - [plogins.com/plogins-recover-pro/pricing/](https://plogins.com/plogins-recover-pro/pricing/)
* **PRO documentation** - [plogins.com/plogins-recover-pro/docs/](https://plogins.com/plogins-recover-pro/docs/)

== Installation ==

1. Install and activate WooCommerce (8.0 or later).
2. Install Recover from the WordPress plugin directory, or upload the `plogins-recover` folder to `/wp-content/plugins/`.
3. Activate the plugin through the **Plugins** screen.
4. Visit **WooCommerce > Recover** to set your timing and customise the email; sensible defaults work out of the box.
5. Abandoned carts and your recovery rate appear under **WooCommerce > Recover Carts**.

== Frequently Asked Questions ==

= Documentation and links =

* **Documentation**: [plogins.com/plogins-recover/docs/](https://plogins.com/plogins-recover/docs/)
* **Plugin page**: [plogins.com/plogins-recover/](https://plogins.com/plogins-recover/)
* **Source code**: [github.com/wppoland/plogins-recover](https://github.com/wppoland/plogins-recover)
* **Bug reports and feature requests**: [github.com/wppoland/plogins-recover/issues](https://github.com/wppoland/plogins-recover/issues)
* **Recover Pro**: [plogins.com/plogins-recover-pro/](https://plogins.com/plogins-recover-pro/)


= Is Recover free? =
Yes. Recover is free and licensed under the GPL.

= Does Recover require WooCommerce? =
Yes. Recover is a WooCommerce extension and requires WooCommerce 8.0 or later. It shows an admin notice and stays inactive if WooCommerce is missing or out of date.

= How is the recovery email sent? =
Every 10 minutes through Action Scheduler, which ships with WooCommerce (hourly through WP-Cron if Action Scheduler is not available). Each run marks carts that have been inactive past your window as abandoned, then emails a recovery link to any abandoned cart that is due, using your own site mailer (`wp_mail`). The worker is idempotent, so a re-run never sends the same step twice: each cart receives the number of reminders you set (1 to 5), spaced by the email delay.

= Is the restore link safe? =
Yes. Each cart has a 64-character cryptographically random token. The restore link contains only that token: no customer id, no email, nothing personal. Without the exact token a cart cannot be restored, so there is no enumeration or IDOR risk.

= Does this comply with GDPR / consent requirements? =
Guest email capture only happens after the shopper ticks a consent checkbox (you can edit the wording, and consent can be required or not). Cart data is stored only in your own database and never sent to any third party. From **WooCommerce > Recover Carts** you can erase all stored cart data for any email address in one click. You remain responsible for your store's privacy policy.

= Where is cart data stored? =
In a custom `{prefix}_recover_carts` table in your WordPress database. Nothing is sent anywhere else.

= How do I remove all plugin data? =
Deleting the plugin from the **Plugins** screen runs the uninstall routine, which drops the `{prefix}_recover_carts` table, removes the `recover_settings` and `recover_db_version` options, and clears the scheduled recovery task.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== External Services ==

Recover does not connect to any external services. Recovery emails are sent through your own site's WordPress mailer (`wp_mail`), and all cart data stays in your WordPress database.

== Screenshots ==

1. The recovery email as the shopper gets it: each product with its photo, quantity and price, the cart total and a button back to checkout.
2. Abandoned cart list with pending / abandoned / recovered counts and recovery rate.
3. The settings screen: when a cart counts as abandoned, when the email goes out, and the wording of the email itself.

== Translations ==

Plogins Recover is fully translatable and ships the `plogins-recover.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Recover stores abandoned carts with the shopper's email address and consent flag in your WordPress database (deleted after 90 days by default) and emails the shopper a recovery message through your site's own mail setup; it sets no cookies of its own, sends nothing off-site and hooks into the WordPress personal data export and erasure tools.

Full details: [plogins.com/plogins-recover/privacy/](https://plogins.com/plogins-recover/privacy/)

== Changelog ==

= 1.4.6 =
* Security (low): the checkout capture limit could be sidestepped by rotating IPv6 addresses or by opening new sessions, so one inbox could still receive repeated recovery emails. The limit now covers a whole IPv6 network block and each email address is tied to one cart session a day.

= 1.4.5 =
* Security (low): anyone could attach unlimited email addresses to abandoned carts through the checkout capture request, so the shop could be made to send recovery emails to people who never visited it. Captures are now limited per visitor address.

= 1.4.4 =
* Removed an unused field from the PRO notice config that still carried old release wording.

= 1.4.3 =
* PRO notice on the settings screen: plainer wording and plain quotes in the feature cards.

= 1.4.2 =
* The PRO notice on the settings screen describes each PRO feature the way the PRO plugin ships it.

= 1.4.1 =
* Fixed: an updated shop that never set "Delete carts after (days)" got the new-install default of 90, so a worker run deleted every cart last changed more than 90 days ago. Such shops now keep their carts (0) until you set a period in the settings; a new install still starts at 90.

= 1.4.0 =
* Added: "Match WooCommerce emails". The reminder takes its colours and header image from WooCommerce > Settings > Emails, with a plain button in your base colour (dark or light text picked for contrast), so it looks like your order emails. Products without their own image are listed without the grey placeholder.

= 1.3.1 =
* Plugins list shows shortcuts to the settings screens.

= 1.3.0 =
* Added: "Delete carts after (days)", default 90. Carts, with the email and consent stored for them, are deleted that long after their last change, also while recovery is switched off. 0 keeps them as before.

= 1.2.0 =
* Added: "Use an existing consent checkbox". Point Recover at a consent checkbox another plugin already shows at checkout (a marketing consent that covers cart reminders) and it draws no box of its own, so shoppers tick one box instead of two.

= 1.1.6 =
* Fixed: shop managers could open the Recover settings screen but saving it failed with "Sorry, you are not allowed to manage options for this site."

= 1.1.5 =
* Fixed: deleting the plugin on a multisite network now removes its abandoned-cart table, settings and scheduled job from every site, not only the main one.

= 1.1.4 =
* The Upgrade to PRO links open the pricing page in the admin's language where plogins.com has one, and tell plogins.com which plugin the visit came from (utm_source, utm_medium and utm_campaign in the link). Nothing is sent from your site.
* Readme: the PRO section lists what the free plugin includes and what the paid edition adds as two lists, which WordPress.org can display (it does not display tables).

= 1.1.3 =
* Readme only: a PRO section with links to the paid edition.

= 1.1.2 =
* Fix: on the block checkout the consent checkbox for guest email capture was drawn inside the email field, on top of its label. It now sits below the field, and if the checkout redraws the field the checkbox comes back with the shopper's choice kept.
* Fix: guest email capture no longer depends on the block checkout being on screen before the capture script loads, and keeps working after the checkout redraws its fields. Without the ticked consent box nothing is sent, as before.

= 1.1.1 =
* The recovery email no longer shows the captured cart total when a product in the cart has since been deleted, so the total never contradicts the products listed above it.

= 1.1.0 =
* The recovery email now lists the products left in the cart: thumbnail, name, quantity and line price, plus the cart total in the currency the cart was captured in. Products deleted since then are left out.
* The recovery worker runs every 10 minutes through Action Scheduler instead of hourly WP-Cron, so the email goes out close to the delay you set rather than up to an hour later. Existing sites move over on update; WP-Cron stays as the fallback.
* Two overlapping worker runs can no longer send the same reminder twice or reset the time a cart was abandoned.

= 1.0.21 =
* An order placed from a cart that was never abandoned no longer counts as a recovered cart; it inflated the recovery rate with every ordinary checkout. Such a cart is now removed when the order is placed.
* Line breaks in the recovery email body text now show in the email instead of running together on one line.
* FAQ corrected: a cart receives the number of reminders you set, not always a single email.

= 1.0.20 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.0.19 =
* Display name drops the "Plogins " prefix. The slug, the text domain and every option key are unchanged, so nothing on an existing install moves.

= 1.0.18 =
* Fixed the second screenshot caption on the WordPress.org listing. It promised "the recovery email with its one-click Complete my order button" while the image beside it was the settings screen, so the listing described a screen no visitor could see.

= 1.0.17 =
* The sidebar upgrade promo now follows the same dismissal as the banner. Dismissing the banner used to leave a full-height advert on the settings screen for good, which is not what the WordPress.org guideline on upgrade prompts means by used with moderation.

= 1.0.16 =
* Changed: the listing now says a paid edition exists and what it adds. It never did, so anyone reading the WordPress.org page had no way of knowing there was one.

= 1.0.15 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: the link under the timing fields had an arrow glyph inside the translatable string, so every translator had to carry the arrow and any locale that dropped it changed the layout. The label is plain text now.
* Fixed: the German translation of the subject-line help carried two zero-width spaces, invisible in the editor and passed through to the screen.
* Changed: Polish, German and Spanish are complete again at 93 of 93 strings. Twenty strings added since the last refresh, among them the whole cart search and the reminder plan, had no translation at all.

= 1.0.14 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.13 =
* Changed: **Number of reminders** now shows the plan it makes. That field and **Email delay (minutes)** only mean anything together, and neither could show it alone, so the sequence is now listed under the field, counted from the moment a cart is marked abandoned. Steps ease in and out as you change the count, so you watch the campaign grow or shrink instead of having to save to find out. The list is rendered from the saved settings, so it is correct with JavaScript switched off too.
* Changed: the field now carries the upper bound it always had. Anything above 5 was silently clamped down to 5 on save; the input says 1 to 5 now, so the browser stops you before the save does.
* Fixed: the muted grey used across this screen measured 4.24:1 against the wp-admin background, under the 4.5:1 WCAG AA asks for text. That covered the next-run line, the card labels and the promo copy. It is 5.38:1 now.
* Changed: every text, number and multiline field on the settings screen ties its help text to the input with `aria-describedby`, so a screen reader reads the explanation with the field rather than leaving it to be found on its own.

= 1.0.12 =
* New: **Number of reminders**, from 1 to 5, under Timing. The sequence engine was always in the plugin, but the count was pinned to 1 in code with no way for a merchant to change it. That made it a built-in feature the plugin refused to run, which the WordPress.org guidelines do not allow, so it is a setting now. Existing shops keep sending one reminder until they raise it.
* The reminders are spaced by the existing Email delay, and every one of them uses the same subject and body. Different copy per step, and a coupon on a chosen step, are what the paid edition adds on top.
* Fixed: exporting personal data crashed for any shopper who had an abandoned cart. The export cast a date object straight to a string, which is a fatal in PHP, so the one request a shop is obliged to be able to answer was the one that failed. The date is formatted now.

= 1.0.11 =
* The translation template was regenerated. It still named an older version of the plugin and pointed at source lines that had since moved, which is what translation tools read to show a string in context.

= 1.0.10 =
* Renamed to Plogins Recover - Abandoned Cart for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.9 =
* Removed the "Tested up to" header from the main PHP file. It belongs in readme.txt only, where it is already declared; present in both, the header can override the readme and show a compatibility version that was never intended.

= 1.0.8 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.7 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.6 =
* Logged-in customers now receive recovery emails again. With "Require consent" on, their carts were saved but never emailed, even though the consent checkbox is only ever shown to guests.

= 1.0.4 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.3 =
* Accessibility improvements to the admin and storefront markup.
* Fixed low-contrast admin headings under an OS dark-mode preference.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.1.3 =
* Renamed to Plogins Recover for WooCommerce for a more distinctive plugin name.

= 0.1.2 =
* `recover/email_sent` action after a recovery email is accepted by wp_mail.
* `recover/cart_recovered` action when a cart is marked recovered.
* `CartRepository::findById()` for cart lookup by primary key.

= 0.1.1 =
* Multi-email recovery sequences: `recover/max_emails`, `recover/email_step_delay`,
  `recover/email/template_args`, and a third `$step` argument on `recover/email/args`.
* Cron worker increments `emails_sent` and schedules follow-ups from `last_email_at`.

= 0.1.0 =
* Initial release.

== Upgrade Notice ==

= 1.4.6 =
Security release. Only sites with guest capture on were exposed; nothing beyond updating is needed.

= 1.4.5 =
Security release. Default installs with guest capture on were exposed to unsolicited recovery emails being triggered; nothing beyond updating is needed.
