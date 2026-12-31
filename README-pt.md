# Pacote de idioma português para o [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/portuguese?color=success&label=stable)](https://packagist.org/packages/flarum-lang/portuguese)
[![License](https://img.shields.io/packagist/l/flarum-lang/portuguese)](https://packagist.org/packages/flarum-lang/portuguese)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/portuguese)](https://packagist.org/packages/flarum-lang/portuguese/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/portuguese)](https://packagist.org/packages/flarum-lang/portuguese/stats)

Traduções em português para o Flarum e extensões populares ([lista completa](#estado-das-traduções)). Requer o Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> ou mais recente.

[Read in English](https://github.com/flarum-lang/portuguese/blob/2.x/README.md)

<!-- flarum-lines-start -->

Está a ver o pacote de idioma para o **Flarum 2.x**. Pode verificar que versão o seu fórum usa no painel principal da administração.

O seu fórum usa o Flarum 1.x? [Ir para o pacote de idioma do Flarum 1.x](https://github.com/flarum-lang/portuguese/tree/master).

<!-- flarum-lines-stop -->


## Como traduzir

**[Traduzir para português no Weblate](https://weblate.rob006.net/languages/pt/flarum2/)**

As traduções são feitas no Weblate, sem ser preciso saber programar ou usar Git. Também pode abrir um pull request em [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (ramo `flarum2`, diretório `translations/pt/`). Não edite os ficheiros de tradução neste repositório: são gerados automaticamente e as suas alterações seriam substituídas.


## Responsáveis

<!-- maintainers-start -->

**Este pacote de idioma não tem nenhum responsável.** Ninguém revê as traduções, e as novas versões são publicadas automaticamente ao fim de cerca de uma semana.

Se fala este idioma e quer cuidar deste pacote de idioma, escreva [nesta discussão](https://discuss.flarum.org/d/27519-the-flarum-language-project).

<!-- maintainers-stop -->


## Instalação

Com o [Composer](https://getcomposer.org/), no diretório do seu fórum:

<!-- install-command-start -->

```console
composer require "flarum-lang/portuguese:*"
```

<!-- install-command-stop -->

Com o [Extension Manager](https://github.com/flarum/extension-manager): procure `flarum-lang/portuguese` no painel de administração e instale.

Depois, ative o pacote de idioma no painel de administração. Pode defini-lo como idioma padrão na página *Básico* (*Basics*).


## Atualização

```console
composer update flarum-lang/portuguese
php flarum cache:clear
```

O Extension Manager limpa a cache automaticamente.


## Versão instável

A versão instável contém as traduções mais recentes, antes de serem revistas e lançadas. Instale-a com o Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/portuguese:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Para voltar às versões estáveis, execute o comando da secção [Instalação](#instalação) e limpe a cache.


## Problemas e sugestões

Comunique-os no [GitHub](https://github.com/flarum-lang/portuguese/issues) ou no [fórum](https://discuss.flarum.org/d/40209).


## Estado das traduções

### Núcleo do Flarum

| Componente | Estado |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/pt/) |
| Validation | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/pt/) |

### Extensões oficiais

<!-- flarum-extensions-list-start -->

| Extensão | Estado |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/pt/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/pt/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/pt/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/pt/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/pt/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/pt/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/pt/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/pt/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/pt/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/pt/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/pt/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/pt/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/pt/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/pt/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/pt/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/pt/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/pt/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/pt/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/pt/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/pt/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/pt/) |

<!-- flarum-extensions-list-stop -->

### Extensões do Friends of Flarum

<!-- fof-extensions-list-start -->

| Extensão | Estado |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/pt/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/pt/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/pt/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/pt/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/pt/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/pt/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/pt/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/pt/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/pt/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/pt/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/pt/) |
| [`fof/first-post-approval`](https://github.com/FriendsOfFlarum/first-post-approval) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-first-post-approval/pt/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/pt/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/pt/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/pt/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/pt/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/pt/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/pt/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/pt/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/pt/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/pt/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/pt/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/pt/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/pt/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/pt/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/pt/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/pt/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwa/pt/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/pt/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/pt/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/pt/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/pt/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/pt/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-seo/pt/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/pt/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-signature/pt/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/pt/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/pt/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/pt/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/pt/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/pt/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/pt/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/pt/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/pt/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/pt/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/pt/) |

<!-- fof-extensions-list-stop -->

### Extensões da comunidade

<!-- various-extensions-list-start -->

| Extensão | Estado |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/pt/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/pt/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/pt/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/pt/) |
| [`dashzeveg/flarum-ads-manager`](https://github.com/dashzeveg/flarum-ads-manager) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/dashzeveg-ads-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/dashzeveg-ads-manager/pt/) |
| [`ernestdefoe/velvet-rope`](https://github.com/ernestdefoe/velvet-rope) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/ernestdefoe-velvet-rope/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ernestdefoe-velvet-rope/pt/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/pt/) |
| [`huseyinfiliz/modern-footer`](https://github.com/huseyinfiliz/modern-footer) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/huseyinfiliz-modern-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-modern-footer/pt/) |
| [`huseyinfiliz/stickiest`](https://github.com/huseyinfiliz/stickiest) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/huseyinfiliz-stickiest/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-stickiest/pt/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/pt/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/pt/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/pt/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/pt/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/pt/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/pt/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/pt/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/pt/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/pt/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/pt/) |
| [`shebaoting/flarum-dependency-collector`](https://github.com/shebaoting/flarum-dependency-collector) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/shebaoting-dependency-collector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-dependency-collector/pt/) |
| [`shebaoting/flarum-money`](https://github.com/shebaoting/flarum-money) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/shebaoting-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-money/pt/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/pt/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/pt/) |
| [`sycho/flarum-github-milestone`](https://github.com/SychO9/flarum-github-milestone) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/sycho-github-milestone/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-github-milestone/pt/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/pt/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/pt/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/pt/) |
| [`tapao/auto-ai-moderation`](https://github.com/Tapao-NonSen/Auto-AI-Moderation) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/tapao-auto-ai-moderation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tapao-auto-ai-moderation/pt/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/pt/) |
| [`vlssu/flarum-cravatar`](https://github.com/vlssu/flarum-cravatar) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/vlssu-cravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/vlssu-cravatar/pt/) |
| [`walsgit/flarum-discussion-cards`](https://github.com/WalsGit/flarum-discussion-cards) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/walsgit-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-discussion-cards/pt/) |
| [`walsgit/recycle-bin`](https://github.com/WalsGit/recycle-bin) | [![Estado da tradução](https://weblate.rob006.net/widgets/flarum2/pt/walsgit-recycle-bin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/walsgit-recycle-bin/pt/) |

<!-- various-extensions-list-stop -->

### Extensões premium

<!-- premium-extensions-list-start -->

| Extensão | Estado |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Créditos

Este pacote de idioma faz parte do [coletivo de traduções do Flarum](https://github.com/rob006-software/flarum-translations).

As traduções das datas provêm do [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/pt.js).
