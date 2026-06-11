# 302 and temporary

A 302 redirect tells engines that a page has moved temporarily and that the original URL will return, so engines should keep the original URL indexed and keep its ranking value with it rather than transferring it. The 302 is the right choice only when the move is genuinely temporary. Using it for a permanent move is one of the most common redirect mistakes, because it withholds the value transfer that a permanent move needs.

## What temporary means here

A 302 declares that the content is being served from a different URL for now, but the original address remains the real home and will be used again. Engines respond by keeping the original URL in their index and keeping its accumulated ranking value attached to it, on the understanding that it is coming back. They do not transfer the value to the destination, because the destination is only a stand-in. This is the correct behavior when the situation is genuinely short-lived: you do not want engines to treat a temporary detour as a permanent move and start replacing your real URL with the stand-in.

## It keeps the value with the original

The defining property of a 302, in contrast to a 301, is that it does not pass the ranking value to the destination; it keeps the value with the original URL. This is appropriate for a temporary move, where transferring the value would be wrong, since the original is returning and should retain its standing. But it is exactly the wrong behavior for a permanent move, where you want the value to transfer. The whole distinction between the two redirect types comes down to this: 301 moves the value, 302 keeps it in place. Choosing based on whether the original URL will genuinely return is choosing based on where the value should end up.

## When a temporary redirect fits

The 302 fits the narrow set of situations where the original URL really will come back. A page temporarily down for maintenance, redirected to a notice while it is fixed, is a genuine temporary case. A page temporarily routed elsewhere for a short-lived reason, with the original returning afterward, fits too. The test is simple: will the original URL be the real, used address again soon? If yes, the temporary redirect is correct, because it preserves the original's standing through the detour. If no, the move is permanent and the 302 is the wrong tool.

## The danger of using it for a permanent move

The common and costly error is using a 302 for a move that is actually permanent, often by default or by mistake, because some systems use a temporary redirect as their default. When this happens, engines keep treating the old URL as the real one and do not transfer the value to the new URL, so the new URL never inherits the standing the old one built, and the value stays stranded at a URL you have actually abandoned. The move looks fine to visitors, who reach the destination either way, but the search value silently fails to transfer. This is why it matters to choose deliberately: a permanent move with a temporary redirect quietly loses the ranking benefit the move should have preserved.

## Confirm what your system defaults to

Because some platforms and frameworks issue a temporary redirect by default unless told otherwise, it is worth confirming which type your redirects actually use, rather than assuming. A redirect that looks correct to a visitor can be the wrong type under the hood, sending engines the temporary signal when you meant permanent. Checking the actual status code your redirects return, and ensuring permanent moves use the permanent code, catches this. The visitor experience does not reveal the difference, so the only way to know you are passing value correctly is to verify the code, which the page on mistakes returns to.
