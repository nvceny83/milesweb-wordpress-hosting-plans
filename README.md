# MilesWeb WordPress hosting: is ₹69/mo real, what does ₹299 add, and what happens at renewal? (all plans compared)

MilesWeb sells WordPress hosting from three regional storefronts, and the number you see depends on which one you land on: **₹69/mo** on the Indian site for a 36-month term before 18% GST, **$11.99/mo** on the international site, and **£5.99/mo** on the UK site for managed plans. A blog with modest traffic runs fine on the cheapest shared tier. WooCommerce stores and sites past roughly 10,000 monthly visitors are the ones MilesWeb itself points at managed hosting, which is where ₹299/mo comes in.

What follows is what each tier actually includes, the renewal rates that decide whether the headline price holds, and the two or three features in the managed stack that earn their money on a normal site.

> **Short version:** one WordPress site with ordinary blog or brochure traffic, take the ₹69 Starter tier (1 site, 10 GB NVMe, daily backups) and revisit when traffic grows. Running WooCommerce or hosting client sites, price out the ₹299 cloud tier. All plans carry a 30-day money-back guarantee.
>
> 👉 [Compare current MilesWeb WordPress hosting plans and prices](https://my.milesweb.com/aff.php?aff=8575)

## All MilesWeb WordPress plans, by storefront

The Indian storefront is the only one publishing a full grid of named plans with limits, so it gets its own table. All figures below are 36-month prices, exclude 18% GST, and were listed on the .in plan cards in November 2026.

| Plan | Sites and storage | Price/mo | Renews at | Buy |
| --- | --- | --- | --- | --- |
| Starter | 1 site, 10 GB NVMe, 1 mailbox | ₹69 | ₹149 | [Starter](https://my.milesweb.com/aff.php?aff=8575) |
| Premium | 25 sites, 50 GB NVMe, 50 mailboxes | ₹99 | ₹219 | [Premium](https://my.milesweb.com/aff.php?aff=8575) |
| Unlimited | Unlimited sites, 75 GB NVMe | ₹149 | ₹329 | [Unlimited](https://my.milesweb.com/aff.php?aff=8575) |
| Cloud Startup (managed) | Unlimited sites, 100 GB NVMe | ₹299 | ₹799 | [Cloud Startup](https://my.milesweb.com/aff.php?aff=8575) |

The other two storefronts quote in their own currency and don't publish the same plan names:

| Storefront | Entry price | What's attached |
| --- | --- | --- |
| milesweb.com (USD) | $11.99/mo | Plan table shows a 100-website/100 GB NVMe config and a 200-website/200 GB NVMe config, both with LiteSpeed + LSCache, daily backups, free migration, free domain ($15.00 value), Cloudflare CDN, unmetered bandwidth |
| milesweb.com Cloud/Enterprise (USD) | from $64.99/mo | Dedicated-resource tiers up to 400 websites, 12 GB RAM, 6 CPU cores, 300 PHP workers, 350 GB NVMe |
| milesweb.co.uk (GBP) | £5.99/mo | Managed WordPress with unlimited staging areas, WP-CLI, object cache, on-demand backups |

Two caveats on the USD figures. The .com plan table lists two configurations but the page doesn't state which one carries the $11.99 entry price, and the same page runs promotional banners that rotate, so the headline number you land on may not match the cart. Treat the plan table and checkout as the source of truth, not the banner. The $64.99 Enterprise figure is a starting price for a tier built for high-traffic sites, not a price for a single small blog.

## What ₹69 actually costs once the term and GST land

₹69 is a real price. It's also a 36-month price with tax excluded, and those two facts change the total more than the headline suggests.

Take the Starter plan: ₹69 × 36 months = ₹2,484, plus 18% GST brings the first term to about **₹2,931 paid up front**. The renewal line on the plan card reads ₹149/mo, which is 2.2 times the intro rate. On another 36-month term that works out to roughly ₹6,330 including GST.

The same arithmetic applies upward. Cloud Startup at ₹299/mo over 36 months is ₹10,764 before tax, about **₹12,702 with GST**, and it renews at ₹799/mo, roughly 2.7 times the entry rate.

MilesWeb's .in pages have carried a "same price at renewal" banner, and the plan cards have listed higher renewal rates at the same time. The banner and the cards disagree, so the only reliable number is the renewal line that appears in the cart before you pay. If a low entry price only works because the term is long, you want to know what the second term costs before you commit three years.

## ₹69 vs ₹299: the real dividing line

MilesWeb's own explanation of the difference is more concrete than most: shared hosting puts your site on a server with hundreds of others, where resources are shared and support is general. Managed WordPress gives you isolated resources, a server stack built for WordPress, a staging environment, and support from people who work on WordPress daily.

What that means in practice is a ceiling. MilesWeb names the point where shared hosting starts to show its limits at around 10,000 monthly visitors, with symptoms you'd recognise: a slow admin dashboard, laggy front-end pages, and search rankings sliding as load times creep up.

Below that line, the ₹230/mo difference between Starter and Cloud Startup buys you insurance against problems you don't have yet. Above it, or the moment a slow checkout costs you an order, the calculation flips.

## What the managed stack does that a ₹69 plan doesn't

Six things in the managed tier are worth understanding, because each one solves a specific failure.

**LiteSpeed with LSCache, NVMe storage, RAID 10.** Page generation and disk reads are usually where WordPress time goes. This stack targets time-to-first-byte directly, which is also what Core Web Vitals measures and what Google's page experience signals track.

**AI WP Optimizer.** It handles image compression, cache tuning, and bottleneck analysis in the background, without you installing and configuring plugins. MilesWeb describes it as unique to them at this price point, which is a vendor claim rather than an independently verified one, so weigh it accordingly.

**Staging.** You clone the live site, test a plugin update or a redesign on the copy, then push it live with one click. The UK site specifies unlimited staging areas. This is the feature that stops a Friday plugin update from becoming a Saturday outage.

**Checkpoints before every update, with 60-second rollback.** WordPress core, plugin and theme updates run automatically, and a checkpoint is saved before each one. If an update breaks something, you restore the previous working version from the mPanel dashboard in under a minute. No developer, no support ticket, no restore-from-backup-that-might-be-a-day-old. This is the single most useful item on the list and the one most hosting write-ups skip.

**WordPress-specific security.** A WP firewall, brute-force protection on wp-login, malware scanning tuned to WordPress vulnerabilities, and daily offsite backups on managed plans. The generic version of this exists on shared hosting too, but the wp-login and plugin-vulnerability focus is specific to how WordPress sites actually get compromised.

**WooCommerce tuning.** Redis object caching, cart session handling and checkout performance configured for WooCommerce rather than left at generic PHP defaults. It's the difference between a store that survives a sale day and one that queues requests while customers abandon carts.

Add mPanel, MilesWeb's own control panel rather than a licensed one, which keeps staging, backups, SSL and performance tools in a single dashboard instead of scattered across plugin screens.

## WooCommerce stores and agencies: where the upgrade pays for itself

A store that slows down on a promotion day loses orders in a way a blog never does. Every extra second of checkout latency is measurable revenue, and that only matters if checkout stays up. The WooCommerce-specific caching and cart session handling above exist for exactly that afternoon, and the LiteSpeed plus NVMe stack is what keeps category and product pages fast while the database is busy.

For agencies the maths is different but the conclusion is similar. Five, ten or twenty client sites on one account means one client's traffic spike can't be allowed to touch another's response times, and no client change should ever go live without a test copy first. Isolated resources plus staging covers both.

If either description matches you, the ₹299 tier is the one to price. If neither does, you're paying for capacity you won't use.

👉 [Start with the managed WordPress cloud plan at ₹299/mo](https://my.milesweb.com/aff.php?aff=8575)

## Who should not buy managed WordPress here

MilesWeb says it themselves, which is rare enough to quote directly: "Managed WordPress isn't for everyone. It's for sites where downtime, slow loading, or a breach would actually cost something." And on the same page: "For a personal blog with minimal traffic, basic shared hosting is fine."

That's the honest filter. A new blog with a few hundred visitors a month, no transactions, and nothing to lose from an hour of downtime should be on the ₹69 Starter tier. Paying triple for staging and rollback protection on a site that has never taken a payment is spending money to feel prepared.

The upgrade starts making sense when a bad hour has a number attached: a store losing checkouts, a lead-gen site losing enquiries, a client site you're contractually responsible for.

## Migration: what actually happens when you switch

Free migration covers your WordPress files, database, emails and DNS records. Most migrations finish within 4–6 hours, and the sequence matters: MilesWeb migrates the site to their servers, you review it there, and only after you're satisfied does the DNS get switched.

That order is the answer to the usual worry about switching hosts. Your existing site keeps serving visitors while the copy is built and checked, so there's no window where the domain points at a half-finished install. You're checking someone else's work against your live site, not debugging DNS at midnight.

👉 [Have MilesWeb migrate your WordPress site for free](https://my.milesweb.com/aff.php?aff=8575)

## Billing, renewals and the refund window

All three storefronts offer a **30-day money-back guarantee**. The .in site also states there's no minimum contract period and you can pick any billing cycle, though the lowest advertised prices are tied to the longest term, which is true of every host selling a ₹69 headline.

Backup frequency depends on the plan: managed tiers advertise daily backups, and some tiers add on-demand restore points on top. Confirm the schedule on the plan you're buying rather than assuming it from the marketing page.

Before you pay, two lines in the cart matter more than the price on the banner. The GST line, because .in prices exclude 18% and the total will be higher than the monthly figure. And the renewal line, because that's the rate that applies after your first term and it's currently 2.2 to 2.7 times the introductory price on the plans where it's published.

## FAQ

**Is ₹69/mo the final price?**
No. It excludes 18% GST, and it requires the 36-month term. The first term on Starter comes to about ₹2,931 including tax.

**Can I buy just one month?**
On the .in site there's no minimum contract, so a shorter cycle is possible. The ₹69 rate is tied to the longest term, and shorter cycles cost more per month.

**How long does a free migration take?**
Most complete in 4 to 6 hours with no downtime, and you review the migrated site before the DNS switch.

**What happens if I cancel?**
The 30-day money-back guarantee applies across the Indian, international and UK storefronts.

**How often are backups taken?**
Daily on managed plans, with on-demand restore on some tiers. Check the specific plan page, since the schedule varies by tier.

## Three rules for picking a plan

Personal blog or brochure site, under 10,000 monthly visitors, no revenue attached: **Starter at ₹69/mo**, and don't buy more until the admin starts feeling slow.

WooCommerce, or a site where an hour of downtime costs actual money: **Cloud Startup at ₹299/mo**. Staging and the 60-second rollback are what you're buying, and they pay for themselves the first time a plugin update breaks a checkout.

Agency or multi-client setup: managed tier, because isolation between client sites isn't optional when one client's launch day is another client's peak traffic.

Two things to confirm before you check out: the total after 18% GST, and the renewal rate attached to the billing cycle you chose. Those two numbers decide what this actually costs, and neither is the figure in the headline.

👉 [Check the current MilesWeb WordPress plans and cart totals](https://my.milesweb.com/aff.php?aff=8575)
