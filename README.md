# SMK DAKA Bug Bounty Security Audit

## Target
- **Main Website**: https://my-project-sage-pi-63.vercel.app
- **WordPress Site**: https://smkdaka.sch.id
- **Bug Bounty Page**: https://my-project-sage-pi-63.vercel.app/bug-bounty

## Summary
| Severity | Count |
|----------|-------|
| HIGH     | 1     |
| MEDIUM   | 3     |
| LOW      | 3     |
| **Total**| **7** |

## Findings

| ID | Severity | Title | Target |
|----|----------|-------|--------|
| SMK-001 | HIGH | CORS Wildcard Misconfiguration | Vercel App |
| SMK-002 | MEDIUM | WordPress User Enumeration via REST API | smkdaka.sch.id |
| SMK-003 | MEDIUM | Google Maps API Key Exposure | Vercel App |
| SMK-004 | MEDIUM | Missing Security Headers on WordPress Site | smkdaka.sch.id |
| SMK-005 | LOW | WordPress Version & Plugin Disclosure | smkdaka.sch.id |
| SMK-006 | LOW | Sensitive Information Leakage | Both |
| SMK-007 | LOW | Exposed API Endpoints | Vercel App |

## Files
- `SMK_DAKA_BugBounty_Report.pdf` - Full audit report with detailed findings
- `*.png` - Screenshots of testing evidence
- `target_bbp_page.json` - Bug bounty page content

## Key Findings Detail

### SMK-001: CORS Wildcard (HIGH)
All endpoints return `Access-Control-Allow-Origin: *`, allowing any domain to make cross-origin requests.

```bash
curl -sI -H "Origin: https://evil.com" https://my-project-sage-pi-63.vercel.app/
# access-control-allow-origin: *
```

### SMK-002: WordPress User Enumeration (MEDIUM)
```bash
curl -s "https://smkdaka.sch.id/wp-json/wp/v2/users"
# Returns: smkdaka (ID:1), warmansyah (ID:5)
```

### SMK-003: Google Maps API Key (MEDIUM)
Key `AIzaSyCmL18misQw9KdwqGaw3zHkitj8vG6QF2Y` exposed in client-side JS.
Static Maps API accessible (HTTP 200).

### SMK-004: Missing Security Headers (MEDIUM)
smkdaka.sch.id lacks: X-Frame-Options, CSP, HSTS, X-Content-Type-Options

## Audit Date
April 20, 2026

## Researcher
Anita Arista
