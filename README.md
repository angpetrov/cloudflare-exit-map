# Leaving Cloudflare: primary-source research notes

The infographic built from these notes: https://angpetrov.github.io/cloudflare-exit-map/

Collected 2026-12-04. Every figure below was read from the source named next to it on that date, unless it is marked otherwise.

## Method and limits

- "Primary research" here means **primary sources**: Cloudflare's SEC filings, its own pricing, terms, developer docs and incident postmortems, and each alternative project's own repository and license file.
- **Not done:** customer interviews, surveys, or performance benchmarks.
- Effort ratings in the infographic are **our estimate**, not a measurement.
- Repo stars and licenses come from the GitHub API on 2026-12-04. A `NOASSERTION` license was resolved by reading the repo's LICENSE file.

## 1. How big Cloudflare is

| Fact | Value | Source |
|---|---|---|
| Websites using Cloudflare | 30.7% of all websites | W3Techs page, title "December 2026", read 2026-12-04 |
| Share of sites whose reverse proxy is known | 86.8% | same page |
| W3Techs CDN-only headline | 25% of all websites as CDN (posting dated 2026-09-04) | same page, "latest related posting" |
| Network footprint | 348 cities | cloudflare.com/network |
| Q3 2026 revenue | $782.5M, +39% YoY | 8-K Ex. 99.1, 2026-11-05 |
| Q3 2026 GAAP operating loss | $67.9M (8.7% of revenue) | same |
| Q3 2026 non-GAAP operating income | $137.1M (17.5%) | same |
| FY2026 revenue guidance | $2,963M to $2,964M | same |
| Revenue outside the US, Q3 2026 | about 48% | 10-Q for the quarter ended 2026-09-30 |

Not verified directly (seen only in search snippets of the 10-Q and the earnings call, so they stay out of the infographic): 5,006 customers above $100k annualized revenue (4,009 a year earlier); "more than 158,000 paying customers" added in Q3 2026.

The two W3Techs figures (30.7% vs 25%) measure different things (reverse proxy vs CDN) and come from different dates. The infographic cites the 30.7% with its date.

## 2. Price list (cloudflare.com/plans, read 2026-12-04)

| Plan | Annual billing | Monthly billing | Notes |
|---|---|---|---|
| Free | $0 | $0 | no SLA |
| Pro | $20/mo | $25/mo | no SLA |
| Business | $200/mo | $250/mo | 100% uptime SLA; partial (CNAME) DNS setup allowed |
| Contract (Enterprise) | custom | custom | 24x7x365 tickets, chat and phone |

- R2 Standard: $0.015 per GB-month, $4.50 per million Class A ops, $0.36 per million Class B ops, **egress free**. Free tier 10 GB-month.
- Workers: 100k requests/day free, then $0.30 per million requests and $0.02 per million CPU-ms.

## 3. Where the lock-in is (Cloudflare's own docs and terms)

1. **Registrar ties the domain to Cloudflare DNS.** Domains registered with Cloudflare Registrar must use Cloudflare nameservers; to use other nameservers you have to transfer the domain to another registrar. ICANN 60-day locks apply after a new registration, a registrar change or a registrant change; 30 days after a move between Cloudflare accounts. (developers.cloudflare.com/registrar/faq)
2. **Free and Pro must hand over the whole zone.** Partial (CNAME) setup, where you keep your own authoritative DNS, is Business and Enterprise only. (developers.cloudflare.com/dns/zone-setups/partial-setup)
3. **CDN terms restrict video and large files.** Outside Enterprise, video and other large files must go through paid products (Stream, Images, Developer Platform). Cloudflare may restrict a zone that serves a disproportionate share of images, audio or other large files. (Service-specific terms, Application Services, CDN section)
4. **Developer-platform bindings.** Code runs on an open runtime (see 5.9), but data sits behind bindings: KV, D1, R2, Queues, Durable Objects.

Exits Cloudflare documents itself:
- DNS: export records as a zone file from the dashboard or `GET /zones/{id}/dns_records/export`. Output carries Cloudflare-only tags (`cf-proxied`, `cf-flatten-cname`, `cf_tags`) that you strip or translate.
- D1: `wrangler d1 export <db> --remote --output=db.sql` gives schema and data as SQL. It does not work on databases with virtual tables (including FTS5), and a running export blocks other queries.
- R2: S3-compatible API, and egress is free, so copying out with an S3 tool (for example rclone) costs nothing in egress.

## 4. Reliability record (Cloudflare's own postmortems)

| Date | What happened | Duration given |
|---|---|---|
| 2025-02-06 | R2 and dependent products outage | not stated |
| 2025-03-21 | R2 elevated errors | not stated |
| 2025-06-12 | Workers KV, Access, WARP, dashboard down (third-party storage dependency) | up to 2h 28m |
| 2025-08-21 | Congestion on links to AWS us-east-1 | not stated |
| 2025-09-12 | Dashboard and APIs | about 1h |
| 2025-11-18 | A doubled Bot Management feature file broke the core proxy. Errors on CDN and security services; Turnstile, Workers KV, dashboard login, Access and Email Security also hit | 11:20 to 17:06 UTC (5h 46m); core traffic largely normal by 14:30 |
| 2025-12-05 | Config change to mitigate a React Server Components vulnerability | about 25 min from 08:47 UTC |
| 2026-01 | 1.1.1.1 change reordered CNAME records and broke some clients | not stated |
| 2026-01-22 | Route leak from a Miami data center | not stated |
| 2026-02-20 | Cleanup task withdrew customer BYOIP routes | not stated |
| 2026-05-01 | "Code Orange: Fail Small" resilience program declared complete | n/a |

To be fair to Cloudflare: it publishes unusually detailed postmortems and ran a dedicated resilience program after the November and December outages. The argument for leaving is **concentration**: one config file took out CDN, bot defense, CAPTCHA, KV and Access together, for about 30% of websites.

## 5. Open-source replacements by feature

Licenses checked against each repo's license file; stars from GitHub on 2026-12-04.

| # | Cloudflare feature | First pick (license, stars) | Also consider | Exit note |
|---|---|---|---|---|
| 1 | Authoritative DNS | PowerDNS Authoritative (GPL-2.0, 4.5k) | NSD (BSD-3), CoreDNS (Apache-2.0, 14.5k); deSEC managed DNS, whose stack is open source (MIT) | Export the zone file, strip `cf-*` tags, run two providers (primary and secondary) |
| 2 | CDN and cache | Apache Traffic Server (Apache-2.0) | Vinyl Cache (ex-Varnish Cache, BSD-2), nginx (BSD-2, 34k) | Open source gives you the cache software; you still need PoPs |
| 3 | Edge proxy and load balancing | HAProxy (GPL-2.0+/LGPL) | Envoy (Apache-2.0, 29k), Traefik (MIT, 66k) | |
| 4 | Universal SSL | Let's Encrypt with Caddy auto-HTTPS (Apache-2.0, 80k) | certbot (Apache-2.0), lego (MIT), cert-manager (Apache-2.0) | Replace Cloudflare Origin CA certs: only Cloudflare's edge trusts them |
| 5 | WAF | OWASP Coraza (Apache-2.0) with OWASP CRS (Apache-2.0) | ModSecurity v3 (Apache-2.0), BunkerWeb (AGPL-3.0) | Custom rules are rewritten from Cloudflare's expression language into SecLang |
| 6 | DDoS protection | CrowdSec (MIT, 16k) for L7, FastNetMon Community (GPL-2.0) for detection | fail2ban (GPL-2.0) | Software can't absorb a volumetric flood: you need upstream scrubbing capacity from your network provider, in the contract |
| 7 | Turnstile and bot defense | Anubis (MIT, 25k) | Cap (Apache-2.0, 8.6k), ALTCHA (MIT) | Proof-of-work challenge, no third-party tracking |
| 8 | Tunnel | frp (Apache-2.0, 111k) | zrok/OpenZiti (Apache-2.0), Headscale (BSD-3, 46k) | |
| 9 | Zero Trust Access | Pomerium (Apache-2.0) | Authelia (Apache-2.0, 30k), Keycloak (Apache-2.0, 38k), oauth2-proxy (MIT) | |
| 10 | Workers | **workerd** (Apache-2.0, 9.5k), Cloudflare's own runtime | Deno (MIT, 109k), Spin (Apache-2.0) | Same code, self-hosted. See below |
| 11 | Durable Objects | workerd (Durable Objects marked "Supported") | Rivet Actors (Apache-2.0) | workerd clustering is `--experimental` |
| 12 | R2 | Garage (AGPL-3.0) | SeaweedFS (Apache-2.0, 36k), Ceph RGW (LGPL), RustFS (Apache-2.0, 37k) | S3 API on both sides; egress out of R2 is free |
| 13 | KV and Queues | Valkey (BSD-3, 28k) | NATS JetStream (Apache-2.0, 21k), RabbitMQ (MPL-2.0) | |
| 14 | D1 | libSQL (MIT, 17k) | rqlite (MIT, 18k) | `wrangler d1 export` gives you SQLite-compatible SQL |
| 15 | Pages | Coolify (Apache-2.0, 68k) | Caddy static, Dokploy (Apache-2.0 core) | |
| 16 | Web Analytics | Umami (MIT, 41k) | Plausible CE (AGPL-3.0), Matomo (GPL-3.0) | |

### workerd: the exit Cloudflare built (from its README, read 2026-12-04)

- Self-hosts Workers and Durable Objects, standalone or as an experimental cluster over an S3 or GCS bucket, with no external consensus service.
- Supported: Workers, Durable Objects, Facets. Experimental: KV and Queues (single instance only), D1, R2, Workflows, Cron Triggers, static assets, Cache API, Secrets Store, rate limits, Python Workers.
- Not supported: Workers AI, AI Search, Vectorize, Hyperdrive, Browser Rendering, Images, Stream, Media Transformations, Email Workers, Containers, Pipelines, Workers for Platforms, VPC Services, mTLS certificates.
- Not a hardened sandbox: the README says to run possibly malicious code inside a VM or another sandbox. Cluster peer traffic is authenticated but unencrypted, so it belongs on a private network.

## 6. Traps found while checking the alternatives

- **MinIO:** GitHub repo archived; README says it is no longer maintained and points to AIStor (free or commercial licenses). The community edition went source-only before that. Do not recommend it as an R2 replacement.
- **Varnish Cache:** GitHub repo archived 2026-02-16; the project moved to a self-hosted Forgejo forge as **Vinyl Cache** (code.vinyl-cache.org). The Vinyl Cache Association was founded 2025-10-29.
- **Open-core licenses:** Pangolin (parts under the Fossorial Commercial License), authentik (enterprise directory under a separate license), Dokploy (`/proprietary` directory), NetBird (BSD-3 client; management, signal and relay under AGPL-3.0). Fine to use; read before you resell.
- **AGPL:** Garage, BunkerWeb, Plausible CE. If you modify one and offer it as a network service, you must publish your changes.

## 7. What open source does not replace

- **Volumetric DDoS absorption.** It needs network capacity, which no software provides. Buy it from transit or hosting providers and put it in the contract.
- **A 348-city anycast footprint.** You trade some latency for control: fewer PoPs, or several smaller CDNs.
- **On-call.** Someone now owns the pager for DNS, certificates and the edge.

## 8. Sites on Cloudflare Free and Pro

### What Free and Pro include (cloudflare.com/plans/network-cdn, read 2026-12-04)

| | Free | Pro ($20/mo yearly, $25 monthly) |
|---|---|---|
| DDoS | Unmetered DDoS protection | same |
| TLS | Universal SSL certificate | same |
| WAF | WAF with Free Managed Ruleset | same |
| Bot mitigation | "Simple bots" | "Easy-to-detect bots" |
| Rules | 70 rules, 10K bulk redirects | 225 rules, 25K bulk redirects |
| Images | none | Lossless image optimization |
| Support | Community forums and docs | Tickets and forums |
| Uptime SLA | none | none (Business and up: 100%) |

### Two more traps (Cloudflare docs)

- **DNSSEC comes off first.** Before changing nameservers, remove the DS record at the registrar and wait for its TTL to expire at the parent zone. Changing nameservers earlier makes validating resolvers return SERVFAIL. A zero-downtime multi-signer path exists only if the new provider accepts external DNSKEY records. (developers.cloudflare.com/dns/dnssec)
- **Email Routing needs Cloudflare DNS.** The docs say you must use Cloudflare DNS to use it. It adds MX, SPF and DKIM records. A new forwarder and MX records must be ready before the switch. (developers.cloudflare.com/email-routing)
- **Where HTTPS ends.** Proxied traffic uses two connections: visitor to Cloudflare, and Cloudflare to origin. In Flexible mode the second one is unencrypted. (developers.cloudflare.com/ssl/origin-configuration/ssl-modes)

### The one-server replacement

| Free/Pro feature | Replacement | Checked |
|---|---|---|
| DNS | deSEC: managed, free, PowerDNS-based (stack MIT), signs zones with DNSSEC automatically, REST API, default minimum TTL 900 s | desec-stack README, deSEC docs |
| Universal SSL | Caddy: HTTPS on by default, certificates from Let's Encrypt with ZeroSSL as fallback, automatic renewal and HTTP to HTTPS redirect | Caddy docs |
| Certificates before the switch | Caddy DNS challenge through the deSEC module (caddy-dns/desec, MIT) | GitHub |
| Unmetered DDoS | Network-level filtering included by the host. Hetzner: free of charge, available to all customers. OVHcloud: included in every product, unmetered, "multi-terabit" scale. Both cover network floods, not application-layer attacks | hetzner.com DDoS page, ovhcloud.com Anti-DDoS page |
| Application-layer floods | CrowdSec with the Caddy bouncer (hslatman/caddy-crowdsec-bouncer, Apache-2.0) | GitHub |
| WAF Free Managed Ruleset | Coraza + OWASP CRS as a Caddy module (corazawaf/coraza-caddy, Apache-2.0) | GitHub |
| Bot mitigation, Turnstile | Anubis (MIT). Its README calls itself "a bit of a nuclear response" that can block good bots such as the Internet Archive unless you configure its bot policy | Anubis README |
| Rules and bulk redirects | Caddyfile `redir` and `header` directives | Caddy docs |
| Pro image optimization | imgproxy (Apache-2.0) or build-time optimization | GitHub |
| Web Analytics | Umami (MIT) | GitHub |
| Email Routing | Stalwart (AGPL-3.0, or the Stalwart Enterprise License) or a hosted forwarder. Forward Email's code is MPL-2.0 plus BSL 1.1 parts, so it is not fully open source | GitHub license files |
| Tunnel | frp (Apache-2.0) with its server on the VPS | GitHub |
| Pages | Caddy serving the build output, or Coolify (Apache-2.0) | GitHub |

### Money, ownership, and when to stay

- **Money is a weak argument.** Free costs $0, so leaving it costs more. Against Pro ($20 a month billed yearly) a small VPS is cheaper on paper (Hetzner's cheapest cloud plan was listed at EUR 5.49 a month excluding VAT on 2026-12-04), but someone's time now goes into the server.
- **The argument is ownership.** Your registrar, your DNS, your TLS keys, your logs, and no shared outage with about 30% of websites.
- **Stay on Cloudflare if** the site draws large attacks often, the audience is worldwide and you have measured that a CDN helps, or nobody can look after a server.

## 9. Corporates: Cloudflare Business and Enterprise to Amazon CloudFront

All AWS figures read from AWS's own pricing pages, SLAs and documentation on 2026-12-04. US prices.

### Price lists side by side

| Tier | Cloudflare | CloudFront flat-rate plan |
|---|---|---|
| Free | $0 | $0 (1M requests, 100 GB, 5 WAF rules) |
| Pro | $20/mo yearly, $25 monthly | $15 (10M requests, 50 TB, 25 WAF rules) |
| Business | $200/mo yearly, $250 monthly; 100% uptime SLA | $200 (125M requests, 50 TB, 50 WAF rules, self-identifying bots); uptime SLA from this tier |
| Top | Enterprise ("Contract"): custom price, 24/7/365 phone support | Premium $1,000 (500M requests, 50 TB); Custom: contact sales |

- CloudFront flat-rate plans are per distribution, with no overage charges. All include DNS, always-on DDoS protection, CDN and edge compute. Private VPC origins and the uptime SLA start at Business. Origin failover starts at Premium.
- CloudFront pay-as-you-go: always free each month 1 TB out, 10M requests, 2M CloudFront Functions invocations. Then $0.085/GB (US, Mexico, Canada, next 9 TB) and $0.0100 per 10,000 HTTPS requests. Origin fetches from any AWS origin are free.
- CloudFront SLA (pay-as-you-go): 99.9% monthly uptime; credits 10% below 99.9%, 25% below 99.0%, 100% below 95.0%. Last updated 2022-05-05.

### Feature map

| Cloudflare | AWS | AWS price or limit |
|---|---|---|
| Authoritative DNS | Route 53 | $0.50 per hosted zone/month (first 25), $0.40 per million standard queries; alias queries to CloudFront free; SLA credits start below 100% monthly uptime |
| CDN | CloudFront | see above |
| Universal/Advanced SSL | ACM public certificates | must be requested or imported in us-east-1 to use with CloudFront; ACM issues RSA keys up to 2048 bits; ACM renews its own certificates |
| WAF, rate limiting | AWS WAF | until 2027-01-31: $5 per web ACL/month, $1 per rule/month, $0.60 per million requests. From 2027-02-01: $0.01 per protected resource-hour, $0.60 per million base requests, $5 per million premium requests |
| Bot Management | AWS WAF Bot Control | Common: $10/month per web ACL + $1 per million requests (first 10M free). Targeted: $10/month + $10 per million (first 1M free) |
| Turnstile | AWS WAF CAPTCHA and Challenge | $0.40 per 1,000 CAPTCHA attempts; $0.40 per million Challenge responses |
| DDoS | Shield Standard / Shield Advanced | Standard: free, automatic, network and transport layer. Advanced: $3,000/month per payer account, 1-year commitment, DDoS cost protection, 24/7 Shield Response Team, AWS WAF included up to 50 billion requests/month |
| Load balancing | Route 53 health checks with weighted or failover routing | $0.50 per health check/month (AWS endpoint), $0.75 (non-AWS) |
| Tunnel | CloudFront VPC origins | ALB, NLB or EC2 in private subnets; the VPC still needs an internet gateway; no gRPC; no Lambda@Edge origin triggers |
| Access (Zero Trust) | AWS Verified Access | $0.27 per application-hour + $0.02 per GB processed (US East) |
| Workers | CloudFront Functions or Lambda@Edge | Functions: JavaScript (ECMAScript 5.1 compliant), sub-millisecond, 2 MB memory, 10 KB code, no request body, one network call to an origin on the same distribution, $0.10 per million. Lambda@Edge: Node.js and Python, up to 30 s, up to 10 GB memory on origin events, 50 MB code, up to 10,000 requests per second per Region, $0.60 per million requests + duration |
| Workers KV | CloudFront KeyValueStore | read from CloudFront Functions (JavaScript runtime 2.0); written through its API |
| Durable Objects | no direct AWS equivalent | run workerd (Apache-2.0) on AWS compute behind CloudFront |
| R2 | S3 | origin fetches to CloudFront free; R2's own egress is free, CloudFront's is not past 1 TB |

### Cutover mechanics (Route 53 + Cloudflare partial setup)

- **Partial setup:** Business and Enterprise zones can be converted from full to CNAME setup in the dashboard. Each proxied hostname then gets a CNAME at the new DNS provider pointing to `{hostname}.cdn.cloudflare.net`, and the `cloudflare-verify` TXT record must stay while the zone is on CNAME setup.
- **Weighted routing:** Route 53 weighted records share the same name and type; each gets a share of traffic equal to its weight over the total. Weight 0 stops traffic. Weights like 1 and 255 send 1/256 of traffic to the first.
- **So, per hostname:** two weighted CNAMEs (to `{hostname}.cdn.cloudflare.net` and to the distribution's `*.cloudfront.net` name) move traffic gradually from Cloudflare to CloudFront.
- **The apex is the exception.** Route 53 cannot hold a CNAME at the zone apex, and alias records only point to selected AWS resources. The apex cannot point at Cloudflare's CNAME target from Route 53, so it moves to CloudFront (alias) in one step.
- **Zone import:** the Route 53 FAQ says it imports standard zone files. Strip Cloudflare's `cf-` tags first.
- **CloudFront alternate domain names** must be covered by the attached certificate's SAN field.

### Concentration on the AWS side

- AWS's post-event summary for 2025-10-19/20 in us-east-1: a latent race condition in DynamoDB's DNS automation left an empty DNS record. From 11:48 PM PDT Oct 19 to 2:20 PM PDT Oct 20 (about 14h 32m), with DynamoDB, EC2 launches, NLB, Lambda, ECS/EKS/Fargate, STS, IAM sign-in, Redshift and others affected. CloudFront is not listed among affected services.
- Certificates for CloudFront live in us-east-1.
- The weighted setup built for the cutover is also a two-CDN setup. Stopping at a split instead of 0/100 keeps a second road open, at the cost of paying for both.


- SEC 8-K Ex. 99.1, Q3 2026 results: https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000060/q326exhibit991.htm
- SEC 10-Q, quarter ended 2026-09-30: https://www.sec.gov/Archives/edgar/data/0001477333/000147733326000061/cloud-20260930.htm
- W3Techs Cloudflare usage: https://w3techs.com/technologies/details/cn-cloudflare
- Cloudflare network: https://www.cloudflare.com/network/
- Cloudflare plans: https://www.cloudflare.com/plans/network-cdn/
- R2 pricing: https://developers.cloudflare.com/r2/pricing/
- Service-specific terms: https://www.cloudflare.com/service-specific-terms-application-services/
- Registrar FAQ: https://developers.cloudflare.com/registrar/faq/
- Partial setup: https://developers.cloudflare.com/dns/zone-setups/partial-setup/
- DNS import and export: https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/
- D1 import and export: https://developers.cloudflare.com/d1/best-practices/import-export-data/
- Postmortem index: https://blog.cloudflare.com/tag/post-mortem/
- Nov 18, 2025 postmortem: https://blog.cloudflare.com/18-november-2025-outage/
- workerd README: https://github.com/cloudflare/workerd
- MinIO README: https://github.com/minio/minio
- Vinyl Cache move notice: https://vinyl-cache.org/organization/moving.html
- Garage: https://garagehq.deuxfleurs.fr/
- Cloudflare DNSSEC: https://developers.cloudflare.com/dns/dnssec/
- Cloudflare Email Routing: https://developers.cloudflare.com/email-routing/get-started/enable-email-routing/
- Cloudflare SSL modes: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/
- Caddy automatic HTTPS: https://caddyserver.com/docs/automatic-https
- deSEC docs: https://desec.readthedocs.io/
- Hetzner DDoS protection: https://www.hetzner.com/unternehmen/ddos-schutz/
- Hetzner Cloud pricing: https://www.hetzner.com/cloud/
- OVHcloud Anti-DDoS: https://www.ovhcloud.com/en/security/anti-ddos/
- Anubis README: https://github.com/TecharoHQ/anubis
- CloudFront flat-rate pricing: https://aws.amazon.com/cloudfront/pricing/
- CloudFront pay-as-you-go pricing: https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/
- CloudFront SLA: https://aws.amazon.com/cloudfront/sla/
- AWS WAF pricing: https://aws.amazon.com/waf/pricing/
- AWS Shield pricing: https://aws.amazon.com/shield/pricing/
- Route 53 pricing: https://aws.amazon.com/route53/pricing/
- Route 53 SLA: https://aws.amazon.com/route53/sla/
- Route 53 weighted routing: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-weighted.html
- Route 53 alias vs CNAME: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html
- CloudFront certificate requirements: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html
- CloudFront Functions vs Lambda@Edge: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html
- CloudFront KeyValueStore: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/kvs-with-functions.html
- CloudFront VPC origins: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html
- AWS Verified Access pricing: https://aws.amazon.com/verified-access/pricing/
- AWS post-event summary, us-east-1, Oct 2025: https://aws.amazon.com/message/101925/
- Cloudflare partial setup steps: https://developers.cloudflare.com/dns/zone-setups/partial-setup/setup/
- Cloudflare Enterprise plan page: https://www.cloudflare.com/plans/enterprise/
- Every other repo: https://github.com/<owner>/<repo> as named in sections 5 and 8
