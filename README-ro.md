# Pachet lingvistic românesc pentru [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/romanian?color=success&label=stable)](https://packagist.org/packages/flarum-lang/romanian)
[![License](https://img.shields.io/packagist/l/flarum-lang/romanian)](https://packagist.org/packages/flarum-lang/romanian)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/romanian)](https://packagist.org/packages/flarum-lang/romanian/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/romanian)](https://packagist.org/packages/flarum-lang/romanian/stats)

Traduceri în limba română pentru Flarum și extensiile populare ([lista completă](#starea-traducerilor)). Necesită Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> sau o versiune mai nouă.

[Read in English](https://github.com/flarum-lang/romanian/blob/2.x/README.md)

<!-- flarum-lines-start -->

Vizualizați pachetul lingvistic pentru **Flarum 2.x**. Puteți verifica ce versiune folosește forumul dumneavoastră în tabloul de bord al panoului de administrare.

Forumul dumneavoastră folosește Flarum 1.x? [Mergeți la pachetul lingvistic pentru Flarum 1.x](https://github.com/flarum-lang/romanian/tree/main).

<!-- flarum-lines-stop -->


## Traducere

**[Traduceți în română pe Weblate](https://weblate.rob006.net/languages/ro/flarum2/)**

Traducerile se fac pe Weblate, nu sunt necesare cunoștințe de programare sau de Git. Puteți deschide și un pull request în [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (ramura `flarum2`, directorul `translations/ro/`). Nu modificați fișierele de traducere din acest depozit: sunt generate automat, iar modificările dumneavoastră ar fi suprascrise.


## Responsabili

<!-- maintainers-start -->

Acest pachet lingvistic este întreținut de [@iorGian](https://github.com/iorGian). Versiunile noi sunt publicate după aprobarea unui responsabil sau automat după aproximativ o săptămână, dacă nu răspunde nimeni.

<!-- maintainers-stop -->


## Instalare

Cu [Composer](https://getcomposer.org/), în directorul forumului:

<!-- install-command-start -->

```console
composer require "flarum-lang/romanian:*"
```

<!-- install-command-stop -->

Cu [Extension Manager](https://github.com/flarum/extension-manager): căutați `flarum-lang/romanian` în panoul de administrare și instalați-l.

Apoi activați pachetul lingvistic în panoul de administrare. Îl puteți seta ca limbă implicită pe pagina *Setări de bază* (*Basics*).


## Actualizare

```console
composer update flarum-lang/romanian
php flarum cache:clear
```

Extension Manager șterge singur memoria cache.


## Versiunea instabilă

Versiunea instabilă conține cele mai noi traduceri, înainte de a fi verificate și lansate. Instalați-o cu Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/romanian:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Pentru a reveni la versiunile stabile, rulați comanda din secțiunea [Instalare](#instalare) și ștergeți memoria cache.


## Probleme și sugestii

Raportați-le pe [GitHub](https://github.com/flarum-lang/romanian/issues) sau pe [forum](https://discuss.flarum.org/d/27531).


## Starea traducerilor

### Nucleul Flarum

| Componentă | Stare |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/ro/) |
| Validation | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/ro/) |

### Extensii oficiale

<!-- flarum-extensions-list-start -->

| Extensie | Stare |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/ro/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/ro/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/ro/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/ro/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/ro/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/ro/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/ro/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/ro/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/ro/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/ro/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/ro/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/ro/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/ro/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/ro/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/ro/) |

<!-- flarum-extensions-list-stop -->

### Extensii Friends of Flarum

<!-- fof-extensions-list-start -->

| Extensie | Stare |
| --- | --- |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/ro/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/ro/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/ro/) |

<!-- fof-extensions-list-stop -->

### Extensii ale comunității

<!-- various-extensions-list-start -->

| Extensie | Stare |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/ro/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/ro/) |
| [`huseyinfiliz/sticky-title`](https://github.com/huseyinfiliz/sticky-title) | [![Starea traducerii](https://weblate.rob006.net/widgets/flarum2/ro/huseyinfiliz-sticky-title/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sticky-title/ro/) |

<!-- various-extensions-list-stop -->

### Extensii premium

<!-- premium-extensions-list-start -->

| Extensie | Stare |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Mulțumiri

Acest pachet lingvistic face parte din [colectivul de traduceri Flarum](https://github.com/rob006-software/flarum-translations).

Traducerile datelor calendaristice provin din [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/ro.js).
