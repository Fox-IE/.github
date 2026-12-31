# FOX-IE

FOX-IE is a modular social platform. Members follow accounts and tags, publish rich posts with images and video, comment, vote, repost, mention others, and receive notifications. The core application covers feeds, media, accounts, the built-in Help center, and site safety. Larger capabilities ship as optional add-ons that a deployment can include or leave out.

## Repositories

### [Fox-IE](https://github.com/Fox-IE/Fox-IE)

The FOX-IE application, foundation packages, and plugin SDK. This repository is for contributors and for people who run a FOX-IE site. It holds the core social features: feeds, rich posts, media, comments, reactions, notifications, accounts, and Help. Add-on packages are discovered when they are present.

### [Fox-IE-Dev](https://github.com/Fox-IE/Fox-IE-Dev)

Private maintainer repository. Maintainers use it to assemble the application with the first-party plugins, and to keep production operations, deploy tooling, and Cursor process for the assembled workspace.

### [Fox-IE-Browser](https://github.com/Fox-IE/Fox-IE-Browser)

Chrome and Firefox extensions for FOX-IE members. The extensions list mention and comment notifications in the browser toolbar, show native alerts, and open the related post or comment. This repository is for people who build and release those extensions.

### [Fox-IE-Creator](https://github.com/Fox-IE/Fox-IE-Creator)

Private creator dashboard add-on. Authors with Creator access use it to see how their own posts perform, including views, impressions, dwell time, video watch, and engagement. Site administrators always have access; other members need Creator access granted by the site team.

### [Fox-IE-Mod](https://github.com/Fox-IE/Fox-IE-Mod)

Private moderator panel add-on. Site administrators and approved moderators use it to review reports, approve sign-ups, filter content, post as the official FOX-IE account, and monitor activity.

### [Fox-IE-Store](https://github.com/Fox-IE/Fox-IE-Store)

Private marketplace add-on. Approved sellers list items, manage a public storefront, and receive payouts. Buyers browse storefronts and listing pages and pay through checkout.

### [Fox-IE-Plugin-Template](https://github.com/Fox-IE/Fox-IE-Plugin-Template)

Public GitHub template for building an external FOX-IE plugin with `@fox-ie/sdk`. Plugin authors start here to add feed post types, pages, APIs, and a plugin-owned database schema.
