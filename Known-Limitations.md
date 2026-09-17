# Known Limitations (by design, not bugs)

These are inherent trade-offs of the architecture, verified through direct testing rather than
assumed — not oversights waiting to be patched.

## Email tracking pixels are increasingly unreliable

Gmail proxies remote images through Google's own servers, and Apple Mail Privacy Protection
pre-fetches every image regardless of whether the recipient opens the email — so a pixel often
logs the *mail provider's* IP, not the recipient's. Redirect and Clone/Preview links are far
more reliable signal sources.

## GPS location requires the browser permission prompt

Hard browser/OS requirement, cannot be bypassed. If the visitor declines, you still get
IP-based geolocation and device fingerprinting from the initial page view, just not precise
GPS coordinates.

## ip-api.com rate limits

The free geolocation API this project uses is HTTP-only and rate-limited to ~45
requests/minute. Results are cached in memory for 6 hours per IP to stay under that limit. Can
be disabled entirely in Settings if you'd rather not make outbound lookups at all — events
still log IP/device/timestamp either way.

## The live-proxy clone engine and JavaScript-heavy sites

See [Live-Proxy Clone Engine](Live-Proxy-Clone-Engine) for the full mechanism. Two residual
gaps remain even with the Service-Worker-based network interception:

**Active bot-mitigation.** A page sitting behind Cloudflare Turnstile, AWS WAF Bot Control,
hCaptcha, PerimeterX, DataDome, etc. will have its challenge relayed faithfully — the HTML, the
challenge JS, its resource fetches — but the challenge widget itself typically refuses to
initialize once it detects it isn't being served from the real origin. This is the anti-bot
vendor's own anti-proxy defense working exactly as designed; no rewriting or interception
technique completes it on the visitor's behalf. Verified directly against a real
AWS-WAF-protected site: the widget's own JS reported "Captcha failed to initialize."

Some sites' anti-bot challenge scripts also perform a full top-level page redirect to what they
believe is their own root-relative path (e.g. `/r/programming/?solution=...`). Since that
redirect lands outside this link's own `/p/{slug}/` scope, it escapes the Service Worker's
control entirely and 404s on this server — a clean failure, not a bug, and not something a
rewriting/interception proxy operating under a shared path namespace (rather than owning the
real domain via DNS) can avoid.

**Dynamically-injected assets in heavy SPAs.** A site whose JS constructs and injects
*additional* `<script>`/resource elements at runtime (rather than the initial HTML containing
every reference) can end up requesting paths the browser resolves incorrectly, most often when
a bundler's own runtime (webpack, etc.) computes a "public path" from its own script's reported
URL. Verified against GitHub: the page shell renders correctly, but some of its dynamically-
loaded interactive-widget scripts 404. The initial page usually still renders correctly even
when this happens.

Neither of these is fixable by adding more code to this project's rewriting/interception
layer — completing them would require running a real headless browser server-side per visitor,
which this project deliberately avoids (heavier, slower, larger attack surface — see
[Architecture](Architecture)).

## Not built, and won't be added

Fake login/credential-harvesting pages, sender/domain spoofing, or anti-spam/AV evasion
tooling. This project stays in the "logging link" lane.
