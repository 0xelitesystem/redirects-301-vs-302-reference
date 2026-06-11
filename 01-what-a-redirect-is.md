# What a redirect is

A redirect is an instruction that sends anyone requesting one URL to a different URL instead. When a browser or a crawler asks for a page that redirects, the server responds not with the page but with a status saying the content is elsewhere and giving the new address, and the requester then goes there. Redirects are how you move content without breaking the old links, keep a site working as its structure changes, and guide both users and engines from outdated addresses to current ones.

## How a redirect works

When a request comes in for a URL that redirects, the server replies with a redirect status code and the destination URL, rather than with page content. The browser or crawler reads this and automatically requests the destination, usually so quickly that a human visitor barely notices. The key parts are the status code, which signals what kind of redirect it is, and the destination, which says where to go. The status code is what tells engines how to treat the move, and getting it right is the substance of redirects done well.

## The status code carries the meaning

There are different redirect status codes, and they mean different things to engines. The two that matter most for everyday site management are the permanent redirect and the temporary redirect, covered on the next pages. The difference is not visible to a human visitor, who ends up at the destination either way, but it is highly visible to engines, which treat a permanent move very differently from a temporary one. This is why redirects are not just a technical convenience but an SEO decision: the code you choose tells engines whether to transfer the page's accumulated value to the new URL or keep it with the old.

## Redirects preserve links and guide crawlers

Two practical purposes drive most redirects. First, they keep existing links working: when content moves, the old URLs that people and other sites link to would otherwise break, and a redirect sends those requests to the new location instead of to an error. Second, they guide engines: a crawler that finds an old URL learns, through the redirect, where the content now lives and how to treat the move. Without redirects, moving or restructuring content would break inbound links and confuse crawlers, losing both visitors and the ranking value tied to the old URLs.

## Why the type matters for SEO

A URL accumulates value over time, links pointing to it, ranking it has earned, recognition from engines, and when you redirect it, the type of redirect determines what happens to that value. A permanent redirect tells engines to transfer the value to the new URL, so the move preserves what the old URL earned. A temporary redirect tells engines the original will return, so they keep the value with the original and do not transfer it. Choosing the wrong type can either strand the value at an old URL you are abandoning or fail to consolidate it at the new one, which is why understanding the distinction is worth the small effort it takes.
