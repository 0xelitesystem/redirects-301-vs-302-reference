# 301: permanent

A 301 redirect tells engines that a page has moved permanently to a new URL, and that the new URL should be treated as the replacement. This is the redirect you use whenever a move is intended to be lasting, which is most of the time. Its defining feature is that it passes the original URL's accumulated ranking value to the new URL, so the move preserves what the old page earned rather than losing it.

## What permanent means here

A 301 declares that the content has a new home and the old address should no longer be used. Engines respond by transferring their understanding of the old URL, its ranking signals, the value of links pointing to it, its place in the index, to the new URL, and over time they replace the old URL with the new one in their index. The old URL effectively becomes the new URL in the engine's eyes. This is exactly what you want when you have genuinely moved content for good: the new URL inherits the standing the old one built up.

## It passes the ranking value

The most important property of a 301 is that it passes the accumulated ranking value to the destination. A page that has earned ranking and links over time has real value tied to its URL, and a permanent move would lose that value if the signals stayed stranded at the abandoned URL. The 301 prevents that loss by telling engines to move the value along with the content. This is why using a 301 for a permanent move is not optional if you care about search: it is the mechanism that carries forward everything the old URL earned, so a redesign or restructure does not reset the page's standing.

## Engines update their index to the new URL

Because a 301 signals a permanent change, engines eventually update their index to show the new URL in place of the old one, and they consolidate the old URL's signals into the new. This is the desired outcome of a permanent move: the new URL becomes the canonical, indexed version, and searchers are sent there. The update is not instant, engines need to recrawl and process the change, but the direction is clear and lasting. A correctly applied 301 results in the new URL fully taking over the old one's position over time.

## Use it for anything lasting

The 301 is the right choice for any move you intend to keep: changing a URL structure, moving a page to a new address, consolidating duplicate pages onto one, switching to a new domain, or retiring an old URL in favor of a current one. In all of these the move is permanent and you want the value to follow, which is precisely what the 301 does. When in doubt about a move that is meant to last, the 301 is the default, because most redirects are permanent and most of the time you want the ranking value transferred. The temporary redirect, covered next, is the exception for the narrower case where the original will genuinely return.
