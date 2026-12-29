# Security Summary

**Reviewed Files**: 14
**Issues Resolved**: 5

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Unvalidated External URLs | `public/js/drive-workspace.js` | 142, 258 | Google Drive `webViewLink` and user `photoURL` values were assigned directly to link `href` and image `src` attributes without checking the URL scheme. | Medium | Fixed | Added `isSafeHttpUrl()` validation allowing only `http:` and `https:` URLs before updating the DOM, plus an initials fallback if an avatar fails to load. |
| SVG Response Isolation | `server.js` | 86, 108 | `/api/qr` returned `image/svg+xml` directly without a restrictive `Content-Security-Policy` header and silently coerced unrecognized `format` query values. | Low | Fixed | Added `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'` on SVG responses and rejected unsupported `format` values with HTTP 400. |
| Unvalidated Lightbox Link | `public/js/app.js` | 698 | Project `data-link` values were assigned directly to the lightbox action `href` without validating the URL protocol. | Low | Fixed | Added `isSafeLinkUrl()` validation permitting only `http:`, `https:`, or `#` before setting `lbLink.href`. |
| Unescaped Template Markup | `public/cv/cv-print.html` | 526 | `renderCV()` built experience, education, certification, project, and skill lists via `innerHTML` without HTML character escaping. | Low | Fixed | Added an `escapeHtml()` helper and wrapped every interpolated field before rendering. |
| Unused Frame Permission | `metadata.json` | 4 | Declared `"camera"` in `requestFramePermissions` even though no camera scanner exists and `Permissions-Policy` blocks `camera=()`. | Low | Fixed | Emptied `requestFramePermissions` so declared frame permissions match active app features. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| Static File Exposure | `server.js` | Express only mounts explicit subdirectories (`/css`, `/js`, `/media`, `/cv`, `/assets`, `/videos`) rather than the repository root, keeping `server.js`, `firebase-applet-config.json`, `lib/`, and `package.json` unreachable over HTTP. |
| Public Firebase Config | `server.js` | `/api/firebase-config` extracts and returns only the six public Firebase web client keys while stripping `oAuthClientId` and `recaptchaSiteKey`. |
| File Download Allowlists | `server.js` | `/videos/download/:file` checks requested filenames against a strict `Set` allowlist; `/cv/download` restricts `lang` strictly to `id` or `en` and `disposition` to `inline` or `attachment`. |
| Security Headers | `server.js` | Sets `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, and disables `x-powered-by`. |
| OAuth Token Handling | `public/js/drive-workspace.js` | Keeps the Google Drive OAuth access token strictly in JavaScript memory (`cachedAccessToken`), clears it on sign-out or HTTP 401, and never persists tokens to `localStorage` or `sessionStorage`. |
| Drive Query Escaping & Safe DOM | `public/js/drive-helpers.js`, `public/js/drive-workspace.js` | Escapes backslashes and single quotes in Drive `q` search queries and renders Drive file names, emails, and errors via `.textContent` instead of raw HTML. |
| Dependency Audit | `package-lock.json` | Production dependency audit (`npm audit --omit=dev`) reported 0 known vulnerabilities. |

## PoC Verification

### Unvalidated External URLs in Drive Workspace UI

#### Summary
| Field | Value |
|---|---|
| Issue Type | Unsafe URL Scheme Handling |
| Impact | Medium |
| Affected File | `public/js/drive-workspace.js:142,258` |
| Test Scenario | A Drive file item containing `webViewLink: "javascript:alert(1)"` or a profile object with `photoURL: "javascript:alert(1)"`. |

#### How It Was Fixed
Added `isSafeHttpUrl()` to parse incoming URLs using the browser `URL` constructor and require either `https:` or `http:` before assigning `openLink.href` or `userAvatarEl.src`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | `renderDriveFiles()` receives a Drive item with `webViewLink: "javascript:alert(1)"`. | Input enters row renderer |
| 2 | `isSafeHttpUrl(file.webViewLink)` parses the URL and checks `parsed.protocol === 'https:' \|\| parsed.protocol === 'http:'` (`public/js/drive-workspace.js:94-102`). | Returns `false` for `javascript:` |
| 3 | The `Open ↗` anchor element is omitted from the row actions (`public/js/drive-workspace.js:265`). | **Handled Safely** |

#### Conclusion
**Fix Verified** - Non-HTTP(S) links and avatar sources cannot be injected into clickable anchors or image sources in the Drive workspace UI.

---

### SVG Response Isolation on QR Endpoint

#### Summary
| Field | Value |
|---|---|
| Issue Type | Active Content in Direct SVG Response |
| Impact | Low |
| Affected File | `server.js:86-112` |
| Test Scenario | Direct browser navigation to `/api/qr?text=<script>alert(1)</script>` or `/api/qr?format=html&text=test`. |

#### How It Was Fixed
Validated the `format` parameter strictly against `svg` and `png`, and added `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'` alongside `X-Content-Type-Options: nosniff` on SVG responses.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Request arrives at `GET /api/qr` (`server.js:80`). | Query parameters parsed |
| 2 | If `format=html` is supplied, `requestedFormat` fails the `svg`/`png` allowlist check (`server.js:86-89`). | Returns HTTP 400 JSON error |
| 3 | For valid SVG requests, `QRCode.toString()` generates vector path geometry without embedding raw query markup, and the response sets `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'` (`server.js:108-112`). | **Handled Safely** |

#### Conclusion
**Fix Verified** - Unsupported QR formats are rejected cleanly and direct SVG views cannot execute scripts in the browser.

---

### Unvalidated Lightbox Link Protocol

#### Summary
| Field | Value |
|---|---|
| Issue Type | Unsafe URL Scheme Handling |
| Impact | Low |
| Affected File | `public/js/app.js:737` |
| Test Scenario | A project card with `data-link="javascript:alert(1)"` opened in the portfolio lightbox modal. |

#### How It Was Fixed
Added `isSafeLinkUrl()` to verify the protocol resolves to `https:`, `http:`, or `#` before setting `lbLink.href`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | `openLightbox(card)` reads `card.dataset.link` (`public/js/app.js:737`). | Candidate URL read |
| 2 | `isSafeLinkUrl(card.dataset.link)` rejects `javascript:` because its protocol is neither `http:` nor `https:` (`public/js/app.js:26-35`). | Returns `false` |
| 3 | `lbLink.href` falls back to `'#'`. | **Handled Safely** |

#### Conclusion
**Fix Verified** - Only HTTP(S) project URLs or safe `#` anchors can be bound to the lightbox action button.

---

### HTML Template Escaping in Printable CV

#### Summary
| Field | Value |
|---|---|
| Issue Type | Unescaped HTML Interpolation |
| Impact | Low |
| Affected File | `public/cv/cv-print.html:502-575` |
| Test Scenario | Rendering a CV entry containing `<img src=x onerror=alert(1)>` in `DATA`. |

#### How It Was Fixed
Added `escapeHtml()` to encode `&`, `<`, `>`, `"`, and `'` before interpolating fields into `innerHTML` templates.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | `renderCV()` iterates experience, education, certification, project, and skill records (`public/cv/cv-print.html:535-575`). | Record strings enter template |
| 2 | Each field passes through `escapeHtml()` (`public/cv/cv-print.html:502-509`), turning `<` and `>` into `&lt;` and `&gt;`. | Markup neutralized |
| 3 | Browser parses escaped text entities rather than executable tags. | **Handled Safely** |

#### Conclusion
**Fix Verified** - HTML metacharacters inside CV records are rendered strictly as text.

---

### Unused Camera Frame Permission

#### Summary
| Field | Value |
|---|---|
| Issue Type | Excess Capability Declaration |
| Impact | Low |
| Affected File | `metadata.json:4` |
| Test Scenario | Inspecting declared frame permissions against active features and server `Permissions-Policy`. |

#### How It Was Fixed
Cleared `requestFramePermissions` to `[]` in `metadata.json`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Runtime reads `metadata.json` (`metadata.json:4`). | `requestFramePermissions` is `[]` |
| 2 | Server continues sending `Permissions-Policy: camera=(), microphone=(), geolocation=()` (`server.js:30`). | **Handled Safely** |

#### Conclusion
**Fix Verified** - Frame permissions align with actual application functionality and HTTP policy headers.
