# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

The fork's owner, watching YouTube content daily through FreeTube on desktop Linux, in windows ranging from about 900px (laptop, resized) to 2560px (large monitor). The job: scan new uploads from subscribed channels, pick something, watch it, and browse channels without ads or Google tracking.

## Product Purpose

FreeTube is an open source Electron desktop YouTube client built for privacy: no ads, no Google cookies or JavaScript, subscriptions, playlists and history stored locally. This fork exists to give it a visual layer as polished as the youtube.com site while keeping FreeTube's privacy model and features.

## Positioning

The YouTube catalog and the familiar YouTube browsing experience, with local-only subscriptions, profiles that group subscriptions into focused feeds, and no account, ads, or tracking.

## Operating Context

- Main surfaces: Subscriptions feed (videos, shorts, live, posts tabs), Watch page (Shaka player, chapters, description, comments, recommendations, live chat, playlists), Channel page, Settings, plus Trending, Popular, History, Playlists, Search.
- Navigation today: TopNav (search, back/forward, profile selector) and SideNav (collapsible).
- Data comes from the built-in extractor or an Invidious instance.

## Capabilities and Constraints

- Stack: Vue 3 + Electron, CSS/SCSS per component, global tokens in `src/renderer/themes.css`, Roboto bundled.
- Fork-only change; upstream acceptance is not a constraint.
- Themes: only the Dark and Light base themes must be supported in the redesign. The other bundled themes (Dracula, Nord, Catppuccin, etc.) may degrade.
- Must work well from about 900px to 2560px wide.
- The FreeTube name and logo stay; no YouTube logos or trademarks in the app chrome.

## Brand Commitments

- Visual bar set by the user: the youtube.com site. Familiar YouTube layout and finish is the explicit goal, not a risk to avoid.
- FreeTube logo (`_icons/`) remains the app identity.

## Evidence on Hand

- Real app content at runtime (thumbnails, avatars, titles). Mockups use synthetic, labeled demo content.

## Product Principles

1. Familiar first: a YouTube user should know where everything is instantly.
2. Content leads: thumbnails and titles carry the screen; chrome recedes.
3. Privacy features stay visible but quiet (profiles, local data, no account prompts).
4. One consistent component vocabulary across feed, watch, channel and settings.
