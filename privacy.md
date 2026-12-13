---
title: Privacy policy
permalink: /privacy/
---

# Pare Down privacy policy

Effective December 7, 2026

Pare Down is a Chrome extension that hides duplicate product tiles (one per
color) on store listing pages. This policy explains what it reads, what it
stores, and where that data goes.

## The short version

Pare Down has no servers. It never sends anything off your computer: no
analytics, no tracking, no ads, and no requests to any website. Everything it
remembers stays in Chrome's own extension storage, and you can delete it at
any time.

## What Pare Down reads

On a store you have set up, Pare Down reads the product tiles on listing pages so it can tell which tiles are
the same product in different colors. To do that it reads each tile's product
name and the page's address. It never reads or stores what you type into a
page, such as passwords, payment details or form entries.

It doesn't read pages on sites you haven't set up. If you click the Pare Down
icon on one, the popup only looks at the site's address, to tell you whether
it's set up.

## What Pare Down stores

**Settings for each store you set up**, kept in Chrome's synced extension
storage (`chrome.storage.sync`):

- the store's web address (for example `www.example.com`);
- the layout you picked: CSS selectors describing a product tile and its
  name, and optionally which part of the address holds the page number;
- whether you've paused Pare Down on that store.

If Chrome sync is turned on, Chrome copies these settings to the other
computers where you're signed in to Chrome, through your Google account. Pare
Down's developer has no access to them.

**A short memory of the pages you've browsed**, kept only on this computer in
Chrome's local extension storage (`chrome.storage.local`), so duplicates from
earlier pages of a product list stay hidden on later pages:

- the address of each product list, without its page number;
- the product names that appeared on each page of it, and when.

This memory is ignored after 24 hours, and Pare Down deletes expired entries
the next time it runs.

## What Pare Down shares

Nothing. No data is sold, transferred, or shared with anyone, and none is used
for advertising, credit decisions, or any purpose other than hiding duplicate
products for you.

## Permissions

- **Storage:** to keep the settings and short-term memory described above.
- **Access to the current tab when you click the toolbar icon (activeTab):**
  so the popup can tell which site you're on.
- **Scripting:** to run Pare Down on the stores you've set up.
- **Access to a store's pages:** Pare Down has access to no stores when you
  install it. It asks for access one store at a time, only when you choose to
  set that store up. For Everlane it has built-in settings, so turning it on
  there is a single click, but it still asks for access first.

## Deleting your data

- **One store:** open the popup on that store and click **Remove settings for
  this site**. This deletes its settings and gives up Pare Down's access to
  it. Its browsed-page memory expires within 24 hours.
- **The browsed-page memory for one product list:** Shift-click the
  Pare Down badge on the page.
- **Everything:** remove Pare Down from Chrome (`chrome://extensions`). Chrome
  deletes all of its stored data.

## Changes

If this policy changes, the new version will be posted at
https://shiwanibisht.github.io/pare-down-site/privacy/ with a new effective
date. Pare Down will never start sending data anywhere without updating this
policy and asking you first.

## Contact

Questions or concerns: email shiwanibisht.dev@gmail.com.
