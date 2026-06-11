# Mistakes and chains

Redirects are simple individually and get messy in aggregate, especially as a site accumulates them over years. The damaging mistakes are using the wrong type, chaining redirects together, creating loops, and pointing them at the wrong place. Each wastes some of the value or the experience a redirect is meant to preserve, and they tend to build up unnoticed until a site is carrying a tangle of them.

## Wrong type for the move

The most consequential mistake, covered earlier, is using a temporary redirect for a permanent move, which withholds the value transfer the move needs and leaves the new URL unable to inherit the old one's standing. This often happens by default, because some systems issue a temporary redirect unless configured otherwise, so a permanent move ends up with a temporary code without anyone choosing it. The fix is to verify the actual status code and ensure permanent moves use the permanent type. The visitor cannot see the difference, so only checking the code reveals it, and the cost of getting it wrong is the silent loss of the move's search benefit.

## Redirect chains

A redirect chain is when one URL redirects to a second, which redirects to a third, and so on before reaching the final destination. Chains arise naturally over time as content moves repeatedly and each move adds another hop instead of updating the earlier redirects. Chains are harmful because each hop adds delay for the visitor and work for the crawler, they can dilute the value passed along the way, and long chains risk crawlers giving up before reaching the destination. The fix is to point each redirect directly at the final destination, collapsing the chain, so the first URL goes straight to the last rather than bouncing through intermediates.

## Redirect loops

A redirect loop is when URLs redirect to each other in a circle, so a request never reaches a real page and instead bounces endlessly until the browser gives up with an error. Loops usually come from configuration mistakes, two redirects that each point at the other, or a rule that inadvertently sends a URL back to itself. A loop breaks the page entirely, since neither visitors nor crawlers can ever reach content. Loops must be found and fixed, because unlike a chain, which is merely inefficient, a loop makes the affected URLs completely inaccessible. Testing redirects after setting them up catches loops before they reach users.

## Redirecting everything to the homepage

A lazy mistake is redirecting many old or removed URLs to the homepage rather than to relevant replacement content. When a specific page is gone, sending its URL to the homepage wastes the value transfer, because the homepage is not the replacement, and it frustrates the visitor who wanted the specific content and lands on a generic page instead. Where a real replacement exists, the redirect should point to it specifically. Where no replacement exists, it is often better to let the URL return a proper not-found status than to misdirect everyone to the homepage, since a mass redirect to the homepage can also be read by engines as an unhelpful pattern.

## Let redirects accumulate and review them

The final, slow mistake is never reviewing redirects, so chains lengthen, some point at destinations that have themselves moved, and the set grows into an unmaintained tangle. Redirects set up correctly can still degrade as the site around them changes, a destination moves and the redirect now points at an outdated URL, or repeated moves build chains. Periodically reviewing the redirects, collapsing chains to point directly at current destinations, removing loops, and confirming types are correct, keeps the set healthy. Like the other technical baselines in this portfolio, redirects are not set once and forgotten; they are maintained, because a site's URL structure keeps evolving and the redirects have to keep pace.
