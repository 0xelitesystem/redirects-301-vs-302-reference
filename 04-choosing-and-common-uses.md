# Choosing and common uses

The choice between a permanent and a temporary redirect comes down to one question: will the original URL genuinely return as the real address? If not, the move is permanent and you use a 301. If yes, it is temporary and you use a 302. Most real-world redirects are permanent, so the 301 is the usual answer, with the 302 reserved for the narrower temporary cases. Here is how that applies to the situations that actually come up.

## The deciding question

Before setting any redirect, ask whether the original URL is going away for good or coming back. Going away for good, you have moved or replaced the content lastingly, means a permanent redirect that transfers the value. Coming back, the original is the real home and this is a detour, means a temporary redirect that keeps the value in place. This single question resolves the choice in almost every case, and it is more reliable than trying to remember rules for specific scenarios, because it goes to the actual meaning of the two redirect types.

## Permanent move situations

Most site changes are permanent moves calling for a 301. Changing a page's URL to a cleaner or restructured address is permanent. Moving the whole site to a new domain is permanent. Consolidating several duplicate or similar pages onto a single canonical one is permanent. Switching the site to secure connections, redirecting the insecure addresses to the secure ones, is permanent. Standardizing on one version of the domain and redirecting the others to it is permanent. In all of these the original URLs are not coming back as real addresses, so the permanent redirect, transferring the value to the destination, is correct.

## Temporary move situations

The temporary redirect fits the smaller set of cases where the original returns. A page taken down briefly for maintenance, with visitors sent to a notice meanwhile, is temporary. A short-lived routing of one URL to another for a specific limited reason, after which the original resumes, is temporary. The common thread is that the original URL remains the intended real address and will be used again shortly, so its value should stay with it. These cases are genuinely less common than permanent moves, which is why the 301 is the default and the 302 is the exception you reach for deliberately when the original truly returns.

## Redirect old URLs rather than letting them break

A general practice, regardless of type, is that when content moves, the old URLs should redirect rather than simply break into errors. Old URLs may have inbound links from other sites, bookmarks, and presence in engines' indexes, and letting them return errors loses the visitors and the value those represent. Redirecting them, with the appropriate type, preserves the links and guides both visitors and crawlers to the current content. Leaving moved content's old URLs to break is a quiet loss that a redirect prevents, which is why moving content and setting up its redirect should go together as one action.

## Point to the real destination, directly

When choosing the destination of a redirect, send it to the actual replacement content, directly, rather than to a generic page or through an intermediate hop. A moved page should redirect to its specific new location, not to the homepage, because a redirect to an unrelated generic page wastes the value transfer and frustrates the visitor who wanted the specific content. Likewise, redirect straight to the final destination rather than through a chain of intermediate redirects, which the next page covers. The cleanest redirect is the right type, pointing directly at the specific real destination, set up at the moment the content moves.
