# IP125 — IP tools

Live site: https://ip125.com/

IP125 is a set of IP tools built by zilong ([@c2w2zq](https://x.com/c2w2zq) on X, [mengxinshashou](https://github.com/mengxinshashou) on GitHub).

The main tool is IP Purity: https://ip125.com/ip-purity/

## What IP Purity does

IP Purity evaluates an IP across 27 indicators and 14 local connection tests, and gives one main score plus per-scenario scores.

- Main score: starts at 100 and deducts by indicator, capped at 0–100.
- Scenario scores (0–100 each, independent of the main score): streaming, AI services, captcha / human verification, account registration and payments, direct email, and social media.
- Indicators include network type (datacenter / residential / native), DNS leak, blacklist hits, ASN reputation and bot-traffic share, TCP fingerprint, timezone and language match with the IP location, reverse DNS, and routing / broadcast-IP consistency.
- Local tests include access speed, exit consistency, service connectivity, WebRTC, DNS, TCP/TLS fingerprints, timezone and language match, IPv6, and captcha environment checks.

A low score means the IP is more likely to trigger verification or risk controls on high-trust platforms. The site recommends testing to 85+ before using an IP for social-media registration or payments.

## Other tools on ip125.com

- IP lookup
- Leak test
- Split-routing test
- Speed test
- Global ping
- Whois / domain lookup, DoH, public DNS and NTP, and developer tools

## Tech

- Next.js
- Client-rendered detection results, with server-side / pre-rendered content being added for the main pages

## In progress

- Fix the page heading structure (h1 for the page title, IP as plain text) and pre-render the core content, FAQ, and an example result so search engines can read it.
- Suppress full-screen ads while a detection is running.
- Unify the score legend (“100起扣” / starts at 100, deductions) and fix contradictory copy.
- Add copy / share (`?ip=` link), re-test, and export for detection results.

## Links

- Live site: https://ip125.com/
- IP Purity: https://ip125.com/ip-purity/
- Author: zilong — X [@c2w2zq](https://x.com/c2w2zq), GitHub [mengxinshashou](https://github.com/mengxinshashou)
