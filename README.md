# Portuguese language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/portuguese?color=success&label=stable)](https://packagist.org/packages/flarum-lang/portuguese)
[![License](https://img.shields.io/packagist/l/flarum-lang/portuguese)](https://packagist.org/packages/flarum-lang/portuguese)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/portuguese)](https://packagist.org/packages/flarum-lang/portuguese/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/portuguese)](https://packagist.org/packages/flarum-lang/portuguese/stats)

Portuguese translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`1.0.0`<!-- flarum-version-stop --> or newer.

[Ler em português](https://github.com/flarum-lang/portuguese/blob/master/README-pt.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 1.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 2.x? [Go to the language pack for Flarum 2.x](https://github.com/flarum-lang/portuguese/tree/2.x).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Portuguese on Weblate](https://weblate.rob006.net/languages/pt/flarum/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (`master` branch, `translations/pt/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

**This language pack has no maintainer.** Nobody reviews its translations, and new versions are published automatically after about a week.

If you speak this language and want to look after this language pack, write in [this discussion](https://discuss.flarum.org/d/27519-the-flarum-language-project).

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/portuguese:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/portuguese` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/portuguese
php flarum cache:clear
```

After updating with Extension Manager, clear the cache in the admin panel: open the *Tools* menu on the dashboard and select *Clear Cache*.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/portuguese:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/portuguese/issues) or on the [forum](https://discuss.flarum.org/d/40209).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/pt/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/pt/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/pt/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/pt/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/pt/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/pt/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/pt/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/pt/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/pt/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/pt/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/pt/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/pt/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/pt/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/pt/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/pt/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/pt/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/pt/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/pt/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/pt/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/pt/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/pt/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/pt/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/pt/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/pt/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/pt/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-doorman/pt/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/pt/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/pt/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/pt/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/pt/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-oauth/pt/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/pt/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-profile-image-crop/pt/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwned-passwords/pt/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/pt/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/pt/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-secure-https/pt/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sentry/pt/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sitemap/pt/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/pt/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/pt/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/pt/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-synopsis/pt/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/pt/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/pt/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/pt/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/pt/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/pt/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-webhooks/pt/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-lscache/pt/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/pt/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/pt/) |
| [`akr/chevereto`](https://github.com/AKR-Developers/flarum-chevereto) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/akr-chevereto/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/akr-chevereto/pt/) |
| [`annonny/flarum-dice`](https://github.com/mizhiyugan529/flarum-dice) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/annonny-dice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/annonny-dice/pt/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/pt/) |
| [`archlinux-de/flarum-click-image`](https://github.com/archlinux-de/flarum-click-image) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/archlinux-de-click-image/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/archlinux-de-click-image/pt/) |
| [`askvortsov/flarum-article-series`](https://github.com/askvortsov1/flarum-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/askvortsov-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-article-series/pt/) |
| [`askvortsov/flarum-auto-moderator`](https://github.com/askvortsov1/flarum-automod) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/askvortsov-auto-moderator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-auto-moderator/pt/) |
| [`clarkwinkelmann/flarum-ext-see-past-first-post`](https://github.com/clarkwinkelmann/flarum-ext-see-past-first-post) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/clarkwinkelmann-see-past-first-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-see-past-first-post/pt/) |
| [`club-1/flarum-ext-server-side-highlight`](https://github.com/club-1/flarum-ext-server-side-highlight) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/club-1-server-side-highlight/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-server-side-highlight/pt/) |
| [`foskym/flarum-activity-graph`](https://github.com/FoskyM/flarum-activity-graph) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/foskym-activity-graph/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/foskym-activity-graph/pt/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-modern-footer/pt/) |
| [`litalino/flarum-auto-post-count-badge`](https://github.com/Litalino/flarum-auto-post-count-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-auto-post-count-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-auto-post-count-badge/pt/) |
| [`litalino/flarum-blog-article-series`](https://github.com/Litalino/flarum-blog-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-blog-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-blog-article-series/pt/) |
| [`litalino/flarum-country-flags`](https://github.com/Litalino/flarum-country-flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-country-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-country-flags/pt/) |
| [`litalino/flarum-geo-weather-widget`](https://github.com/Litalino/flarum-geo-weather-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-geo-weather-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-geo-weather-widget/pt/) |
| [`litalino/flarum-more-bbcode`](https://github.com/Litalino/flarum-more-bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-more-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-more-bbcode/pt/) |
| [`litalino/flarum-related-discussions`](https://github.com/Litalino/flarum-related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-related-discussions/pt/) |
| [`litalino/flarum-top-bar`](https://github.com/Litalino/flarum-top-bar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/litalino-top-bar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-top-bar/pt/) |
| [`littlecxm/flarum-reply-to-see`](https://github.com/littlecxm/flarum-reply-to-see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/littlecxm-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/littlecxm-reply-to-see/pt/) |
| [`madeyedeer/avatar-tools`](https://github.com/MadEyeDeer/avatar-tools) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/madeyedeer-avatar-tools/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-avatar-tools/pt/) |
| [`madeyedeer/flarum-pallet-theme`](https://github.com/MadEyeDeer/flarum-pallet-theme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/madeyedeer-pallet-theme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-pallet-theme/pt/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/maicol07-sso/pt/) |
| [`malago/flarum-ads`](https://github.com/malago86/flarum-ads) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/malago-ads/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-ads/pt/) |
| [`malago/flarum-ext-fancybox`](https://github.com/malago86/flarum-ext-fancybox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/malago-fancybox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-fancybox/pt/) |
| [`marchccc/flarum-ext-mentions-group-users`](https://github.com/Marchccc/flarum-ext-mentions-group-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/marchccc-mentions-group-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/marchccc-mentions-group-users/pt/) |
| [`matteociaroni/flarum-old-content`](https://github.com/matteociaroni/flarum-old-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/matteociaroni-old-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-old-content/pt/) |
| [`matteociaroni/flarum-public-suspensions`](https://github.com/matteociaroni/flarum-public-suspensions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/matteociaroni-public-suspensions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-public-suspensions/pt/) |
| [`matteocontrini/flarum-imgur-upload`](https://github.com/matteocontrini/flarum-imgur-upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/matteocontrini-imgur-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteocontrini-imgur-upload/pt/) |
| [`mattoid/flarum-ext-store`](https://github.com/Mattoids/flarum-ext-store) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/mattoid-store/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/mattoid-store/pt/) |
| [`mattoid/flarum-ext-store-auto-check-in`](https://github.com/Mattoids/flarum-ext-store-auto-check-in) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/mattoid-store-auto-check-in/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/mattoid-store-auto-check-in/pt/) |
| [`mattoid/flarum-ext-store-check-in`](https://github.com/Mattoids/flarum-ext-store-check-in) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/mattoid-store-check-in/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/mattoid-store-check-in/pt/) |
| [`mattoid/flarum-ext-store-invite`](https://github.com/Mattoids/flarum-ext-store-invite) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/mattoid-store-invite/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/mattoid-store-invite/pt/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/pt/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-profile-views/pt/) |
| [`michaelbelgium/flarum-umami`](https://github.com/MichaelBelgium/flarum-umami) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/michaelbelgium-umami/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-umami/pt/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-mybb-to-flarum/pt/) |
| [`migratetoflarum/canonical`](https://github.com/migratetoflarum/canonical) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/migratetoflarum-canonical/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/migratetoflarum-canonical/pt/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/migratetoflarum-fake-data/pt/) |
| [`miniflar/admin-notepad-widget`](https://github.com/miniflar/admin-notepad-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/miniflar-admin-notepad-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-admin-notepad-widget/pt/) |
| [`miniflar/sidenav-download-button`](https://github.com/miniflar/sidenav-download-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/miniflar-sidenav-download-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-sidenav-download-button/pt/) |
| [`miniflar/top-like-givers-widget`](https://github.com/miniflar/top-like-givers-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/miniflar-top-like-givers-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-top-like-givers-widget/pt/) |
| [`muhammedsaidckr/flarum-gemini`](https://github.com/muhammedsaidckr/flarum-gemini) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/muhammedsaidckr-gemini/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/muhammedsaidckr-gemini/pt/) |
| [`nearata/flarum-ext-cakeday`](https://github.com/Nearata/flarum-ext-cakeday) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-cakeday/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-cakeday/pt/) |
| [`nearata/flarum-ext-cloudflare`](https://github.com/Nearata/flarum-ext-cloudflare) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-cloudflare/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-cloudflare/pt/) |
| [`nearata/flarum-ext-dsts`](https://github.com/Nearata/flarum-ext-dsts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-dsts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-dsts/pt/) |
| [`nearata/flarum-ext-embed-twitch`](https://github.com/Nearata/flarum-ext-embed-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-embed-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-twitch/pt/) |
| [`nearata/flarum-ext-embed-video`](https://github.com/Nearata/flarum-ext-embed-video) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-embed-video/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-video/pt/) |
| [`nearata/flarum-ext-maintenance-mode`](https://github.com/Nearata/flarum-ext-maintenance-mode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-maintenance-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-maintenance-mode/pt/) |
| [`nearata/flarum-ext-minecraft-avatars`](https://github.com/Nearata/flarum-ext-minecraft-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-minecraft-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-minecraft-avatars/pt/) |
| [`nearata/flarum-ext-password-strength-enforcer`](https://github.com/Nearata/flarum-ext-password-strength-enforcer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-password-strength-enforcer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-password-strength-enforcer/pt/) |
| [`nearata/flarum-ext-related-discussions`](https://github.com/Nearata/flarum-ext-related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-related-discussions/pt/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/pt/) |
| [`nearata/flarum-ext-tags-color-generator`](https://github.com/Nearata/flarum-ext-tags-color-generator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-tags-color-generator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-tags-color-generator/pt/) |
| [`nearata/flarum-ext-twofactor`](https://github.com/Nearata/flarum-ext-twofactor) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nearata-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-twofactor/pt/) |
| [`neoncube/flarum-private-messages`](https://github.com/neoncube2/flarum-private-messages) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/neoncube-private-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/neoncube-private-messages/pt/) |
| [`nomiscz/flarum-ext-auth-steam`](https://github.com/NomisCZ/flarum-ext-auth-steam) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nomiscz-auth-steam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nomiscz-auth-steam/pt/) |
| [`nomiscz/flarum-ext-auth-wechat`](https://github.com/NomisCZ/flarum-ext-auth-wechat) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nomiscz-auth-wechat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nomiscz-auth-wechat/pt/) |
| [`nosun/reply-to-see`](https://github.com/nosun/flarum-ext-reply2see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nosun-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nosun-reply-to-see/pt/) |
| [`nyu8/flarum-email-filter`](https://github.com/nyu8/flarum-email-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/nyu8-email-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nyu8-email-filter/pt/) |
| [`ordinaryjellyfish/flarum-dicebear`](https://github.com/OrdinaryJellyfish/flarum-dicebear) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ordinaryjellyfish-dicebear/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-dicebear/pt/) |
| [`ordinaryjellyfish/sentra`](https://github.com/OrdinaryJellyfish/sentra) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ordinaryjellyfish-sentra/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-sentra/pt/) |
| [`peruguitar/flarum-ext-user-portrait`](https://github.com/Anexsoft/peruguitar-flarum-ext-user-portrait) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/peruguitar-user-portrait/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/peruguitar-user-portrait/pt/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/pt/) |
| [`rehiy/flarum-reply-to-see`](https://github.com/rehiy/flarum-reply-to-see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/rehiy-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rehiy-reply-to-see/pt/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rob006-last-post-avatar/pt/) |
| [`sas_sam/flarum-regrole`](https://github.com/SasSam/flarum-regrole) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/sas_sam-regrole/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sas_sam-regrole/pt/) |
| [`serakoi/flarum-hideprofile`](https://github.com/ThatKoffe/flarum-hideprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/serakoi-hideprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/serakoi-hideprofile/pt/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/shebaoting-dependency-collector/pt/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/shebaoting-money/pt/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/shebaoting-repost/pt/) |
| [`spookygames/flarum-ext-auth-keycloak`](https://github.com/spookygames/flarum-ext-auth-keycloak) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/spookygames-auth-keycloak/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/spookygames-auth-keycloak/pt/) |
| [`swaggymacro/only-starter`](https://github.com/SwaggyMacro/OnlyStarter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/swaggymacro-only-starter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/swaggymacro-only-starter/pt/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-advanced-extension-categories/pt/) |
| [`sycho/flarum-force-password-reset`](https://github.com/SychO9/flarum-force-password-reset) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/sycho-force-password-reset/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-force-password-reset/pt/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-github-milestone/pt/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-private-facade/pt/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/pt/) |
| [`therealsujitk/flarum-ext-gifs`](https://github.com/therealsujitk/flarum-ext-gifs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/therealsujitk-gifs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/therealsujitk-gifs/pt/) |
| [`tituspijean/flarum-ext-auth-ldap`](https://github.com/tituspijean/flarum-ext-auth-ldap) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/tituspijean-auth-ldap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/tituspijean-auth-ldap/pt/) |
| [`tokenjenny/flarum-ext-web3`](https://github.com/sijad/flarum-ext-web3) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/tokenjenny-web3/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/tokenjenny-web3/pt/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/tpokorra-post-notification/pt/) |
| [`umhelper/oauth-clerk`](https://github.com/UMHelper/flarum-ext-oauth-clerk) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/umhelper-oauth-clerk/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/umhelper-oauth-clerk/pt/) |
| [`vlssu/flarum-cravatar`](https://github.com/vlssu/flarum-cravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/vlssu-cravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/vlssu-cravatar/pt/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/walsgit-discussion-cards/pt/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/walsgit-recycle-bin/pt/) |
| [`webbinaro/flarum-affiliator`](https://github.com/eddiewebb/flarum-affiliator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/webbinaro-affiliator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-affiliator/pt/) |
| [`webbinaro/flarum-age-check`](https://github.com/eddiewebb/flarum-age-check) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/webbinaro-age-check/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-age-check/pt/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/pt/) |
| [`webbinaro/gpx-preview`](https://github.com/eddiewebb/flarum-gpx-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/webbinaro-gpx-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-gpx-preview/pt/) |
| [`widayn/flarum-avatar-cropper`](https://github.com/WiDayn/flarum-avatar-cropper) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/widayn-avatar-cropper/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/widayn-avatar-cropper/pt/) |
| [`wolfgang-demeter/flarum-ext-bbcode-5star-rating`](https://github.com/wolfgang-demeter/flarum-ext-bbcode-5star-rating) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/wolfgang-demeter-bbcode-5star-rating/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/wolfgang-demeter-bbcode-5star-rating/pt/) |
| [`xrh0905/oauth-microsoft`](https://github.com/xrh0905/flarum-ext-oauth-microsoft) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/xrh0905-oauth-microsoft/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xrh0905-oauth-microsoft/pt/) |
| [`xsoft-ict/mason-tag`](https://github.com/xsoft-ict/fof-mason-tag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/xsoft-ict-mason-tag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xsoft-ict-mason-tag/pt/) |
| [`xypp/flarum-answer-bounty`](https://github.com/zxy19/flarum-answer-bounty) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/xypp-answer-bounty/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xypp-answer-bounty/pt/) |
| [`xypp/flarum-invite-user`](https://github.com/zxy19/flarum-invite-user) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/xypp-invite-user/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xypp-invite-user/pt/) |
| [`xypp/forum-quests`](https://github.com/zxy19/flarum-forum-quests) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/xypp-forum-quests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xypp-forum-quests/pt/) |
| [`ziiven/flarum-daily-check-in`](https://github.com/Ziiven/flarum-daily-check-in) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ziiven-daily-check-in/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-daily-check-in/pt/) |
| [`ziiven/flarum-fireworks`](https://github.com/Ziiven/flarum-fireworks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ziiven-fireworks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-fireworks/pt/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`kilowhat/flarum-ext-formulaire`](https://flarum.org/extension/kilowhat/flarum-ext-formulaire) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/kilowhat-formulaire/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kilowhat-formulaire/pt/) |
| [`maicol07/flarum-oidc-client`](https://flarum.org/extension/maicol07/flarum-oidc-client) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/maicol07-oidc-client/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/maicol07-oidc-client/pt/) |
| [`ordinaryjellyfish/automod`](https://flarum.org/extension/ordinaryjellyfish/automod) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ordinaryjellyfish-automod/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ordinaryjellyfish-automod/pt/) |
| [`v17development/flarum-support`](https://flarum.org/extension/v17development/flarum-support) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/v17development-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/v17development-support/pt/) |
| [`xypp/flarum-pay-cccyun`](https://flarum.org/extension/xypp/flarum-pay-cccyun) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/xypp-pay-cccyun/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xypp-pay-cccyun/pt/) |
| [`ziiven/flarum-decoration-store`](https://flarum.org/extension/ziiven/flarum-decoration-store) | [![Translation status](https://weblate.rob006.net/widgets/flarum/pt/ziiven-decoration-store/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-decoration-store/pt/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/pt.js).
