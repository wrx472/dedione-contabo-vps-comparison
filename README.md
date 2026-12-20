# dedione vs contabo: $12.99/Year Against €4.40/Month, What 1 GB and 8 GB Really Buy (Port Speeds and Billing Terms Compared)

Running one small site, a VPN endpoint or a tiny API, and you can put 12 months on a card today: DediOne's Los Angeles 1 GB plan at **$12.99 a year** (about $1.08 a month) is the cheapest way onto a KVM box, with 1 vCPU, 1 GB RAM, 20 GB SSD, a 1 Gbit/s port and 1 TB of monthly transfer.

Need 8 GB of RAM in one go, want to pay monthly, and can live with a 200 Mbit/s port: **Contabo Cloud VPS 4 at €4.40 a month** excluding VAT, with 4 vCPU and 100 GB SSD, at that price for the first 24 months only.

Those two sentences are the whole decision for most people. What follows is the arithmetic behind them, the port speeds that decide whether a box is usable, and the two places where this purchase goes wrong.

> **Quick pick:** if your workload fits in 1 GB and you will keep the box for a year, take DediOne's LAX INTL 1C1G at $12.99/year. If you need 8 GB of RAM now and prefer monthly billing, take Contabo Cloud VPS 4 at €4.40/month for the first 24 months.
> 👉 [Check the $12.99/year Los Angeles 1 GB plan and its stock counter](https://dedione.com/aff.php?aff=786)

## DediOne's plans you can actually verify

DediOne's catalogue is split across several store pages and changes with stock, so here are the three tiers that could be confirmed against the provider's own pricing, read between 18 November and 11 December 2026.

| Plan | Specs | Port and transfer | Price and billing | Order |
| --- | --- | --- | --- | --- |
| LAX INTL 1C1G | 1 vCPU, 1 GB RAM, 20 GB SSD, Los Angeles | 1 Gbit/s, 1 TB/month | $12.99/year (≈$1.08/mo), prepaid 12 months, 11 units left when read | [ Order LAX 1C1G](https://dedione.com/aff.php?aff=786) |
| LA CMIN2 1C1G | 1 vCPU, 1 GB RAM, 10 GB SSD, Los Angeles | 5 Mbit/s, unmetered | $19.99/year (≈$1.67/mo), prepaid 12 months | [ Order CMIN2 1C1G](https://dedione.com/aff.php?aff=786) |
| KC CN 2C2G | 2 vCPU, 2 GB RAM, 50 GB NVMe, Kansas City, China-optimised route | 200 Mbit/s, unmetered | $25.99/year (≈$2.17/mo), prepaid 12 months | [ Order KC 2C2G](https://dedione.com/aff.php?aff=786) |

Read that CMIN2 row twice. It is the same 1 GB of RAM as the $12.99 plan for $7 more a year, and the port is **5 Mbit/s**, roughly 0.6 MB/s in total. The "unmetered" label is technically true and practically useless for anything with images on it.

A fourth plan, a 2 GB global tier at $20.99/year, sat in the same line-up and read zero stock. DediOne's Los Angeles Standard KVM line also lists monthly plans from $3.00 for 512 MB up to $40.00 for 8 GB, and every one of those tiers read zero stock as well. The cheap inventory on this provider is thin and moves.

### DediOne does sell monthly plans, just not the famous one

The $12.99 plan is yearly prepaid, which is what makes it cheap. DediOne's Kansas City Global line bills monthly:

| Plan | RAM / vCPU | NVMe | Price per month |
| --- | --- | --- | --- |
| KC-KVM-512MB | 512 MB / 1 | 10 GB | $2.00 (read zero stock) |
| KC-KVM-1GB | 1 GB / 1 | 20 GB | $3.50 |
| KC-KVM-2GB | 2 GB / 1 | 40 GB | $7.00 |
| KC-KVM-4GB | 4 GB / 2 | 80 GB | $15.00 |
| KC-KVM-8GB | 8 GB / 4 | 160 GB | $30.00 |
| KC-KVM-12GB | 12 GB / 6 | 240 GB | $45.00 |

All of these carry a 1 Gbit/s port, unmetered traffic, one IPv4 plus two IPv6, and sit in Missouri. The 1 GB monthly tier works out to $42 a year against $12.99 for the Los Angeles yearly plan. Here the yearly commitment does what it is supposed to do: you pay a third of the monthly rate in exchange for handing over twelve months at once.

## DediOne vs Contabo, side by side

|  | DediOne LAX INTL 1C1G | Contabo Cloud VPS 4 |
| --- | --- | --- |
| RAM / vCPU / disk | 1 GB / 1 / 20 GB SSD | 8 GB / 4 / 100 GB SSD |
| Port and traffic | 1 Gbit/s port, 1 TB/month | 200 Mbit/s port, traffic unmetered |
| Price | $12.99/year (≈$1.08/mo) | €4.40/month excluding VAT (€0.55 per GB) |
| Billing and price lock | 12 months prepaid, renewal price not published | Monthly, rate held for the first 24 months only |
| RAM cost per year | $12.99 per GB per year | ≈€6.60 per GB per year (€4.40 × 12 ÷ 8 GB) |
| Availability | Limited-time plan page, stock counter | Standard catalogue plan |

Contabo's €0.41 per GB figure that circulates in comparisons belongs to **Cloud VPS 18**: 96 GB of RAM at €39.20 a month. It is the cheapest RAM per gigabyte in Contabo's line-up and irrelevant unless you genuinely need 96 GB. The entry plan sits at €0.55 per GB.

The two per-gigabyte-per-year figures are in different currencies and are not converted here. Read them as a direction, not a precise multiple: Contabo's number lands lower, and DediOne has no 8 GB tier to compare it against in the first place.

## What each option costs over time

DediOne charges **$12.99 once** for twelve months. That is $1.08 a month, and there is no second invoice inside the year.

Contabo charges **€4.40 a month**, so **€52.80 a year** excluding VAT. VAT is added at checkout depending on where you are, and it is real money. Over the promotional term you pay **€105.60 for 24 months**, excluding VAT.

Month 25 is where Contabo's arithmetic stops being knowable from the promo table. The €4.40 rate covers the first 24 months and standard list pricing sits behind it; that list price is not shown next to the offer, and I could not verify it. Three years of DediOne at the current rate would be **$38.97**, assuming the price and the stock survive that long, which is not something the provider has published either.

So the cheap-per-year comparison needs one correction: cheaper per year is not the same as cheaper per gigabyte. DediOne's $12.99 buys 1 GB for twelve months; Contabo's €52.80 buys 8 GB for twelve months. If 1 GB is all you need, DediOne wins on cash outlay by a wide margin. If you need 8 GB, DediOne has nothing to sell you at any price, and the comparison ends there.

## The port is the ceiling, not the traffic number

"Unlimited" and "unmetered" describe what the provider does not count. They say nothing about how fast bytes move.

Contabo's Cloud VPS 4 has a **200 Mbit/s port**, about 25 MB/s at full tilt. A small site will never notice. Serving video, pushing backups or syncing a large photo library will, and no amount of unmetered traffic changes that. Contabo raises the port with the plan, up to 1 Gbit/s at the top of the range.

DediOne's $12.99 plan goes the other way: a **1 Gbit/s port** capped at **1 TB a month**. That is about 33 GB a day, plenty for a small site and a hard stop for anything streaming.

DediOne's $19.99 CMIN2 plan shows the same trade in its most extreme form, with unmetered traffic on a 5 Mbit/s port. That is enough for an SSH session and not enough for a website with images.

Every plan discussed in this article runs on **shared vCPU**. For a blog, a small API or a VPN endpoint, shared cores are fine. For video encoding, a game server or a busy database, they are the wrong purchase at any price on this page, and you should be pricing dedicated-vCPU tiers instead.

## Two places this purchase goes wrong

**The stock counter.** DediOne's cheapest tiers live on limited-time plan pages. When the Los Angeles 1 GB plan was read, 11 units were left, and three of the four $12.99 variants on that same line-up already read zero. The 2 GB global tier at $20.99 read zero. A tier reading zero cannot be provisioned, whatever the price on the page says. If you are planning a migration around a $12.99 box, check the counter first and have a fallback, because the page you bookmarked may not have stock by the time you move.

👉 [See which DediOne tiers are in stock right now](https://dedione.com/aff.php?aff=786)

**The renewal date you will forget.** Contabo's €4.40 is a 24-month rate, and Hostinger's KVM 1 shows how this pattern works in practice: $6.49 a month requires **$155.76 paid today for 24 months**, and the same term renews at **$11.99 a month**, nearly double. Two years is long enough to forget a price. Put month 25 in your calendar the day you order, and note that Contabo's figures exclude VAT while DediOne's dollars do not.

## Who should not buy either of these

If you are hosting **one small site** and nothing else, a shared host or a managed platform costs about the same per month and includes the sysadmin work. A €4.40 server is a worse deal than roughly €6 of managed hosting once your own hours are priced in, and the same logic applies to a $12.99 box that you have to patch yourself.

If you need **someone to fix things**, these price points buy a ticket queue, not a managed service. Nothing in DediOne's published material describes a support commitment I could verify, and Contabo's entry tier is self-managed in the usual sense.

If you might **move provider in three months**, a yearly plan writes off the remaining nine. DediOne's monthly Kansas City line at $3.50 is the escape hatch, at three times the yearly rate.

👉 [Compare DediOne's yearly and monthly plans before you commit](https://dedione.com/aff.php?aff=786)

## A few other options worth knowing

These are alternatives, not recommendations, and they sit outside the DediOne decision:

- **Hetzner CPX02**: €5.49/month excluding VAT for 1 vCPU, 1 GB RAM, 20 GB NVMe and 20 TB of traffic, billed hourly with the monthly price as a cap. Six locations. The one to pick for a box you keep for four days.
- **Rabisu Aydın VPS x4**: $2.39/month (list $2.99) for 4 GB RAM, 2 Ryzen cores and 40 GB NVMe, billed monthly. The port is managed if you sustain more than 100 Mbit/s over six hours.
- **RackNerd 512 MB KVM**: $26.99/year, roughly $2.25/month, with monthly billing available on the same account if you outgrow it.
- **VPSNerds Cloud Geek**: 8 GB RAM and 256 GB RAID-10 SSD at $30.00/year (about $2.50/month) on a 250 Mbit/s port, through 2 January 2027 while stock lasts, with a 6-hour refund window on cloud plans.

## FAQ

**Can I get a refund on DediOne's yearly plan?**
Nothing I could verify states a refund policy for DediOne. Yearly plans are the hardest commitments to unwind, so ask support in writing before you pay, and keep the answer.

**What does Contabo charge after the first 24 months?**
Standard list pricing applies after the promotional term. The exact figure is not shown beside the €4.40 offer, so find it before you order rather than after.

**Is 1 GB enough for WordPress?**
For one small site running WordPress, PHP and MySQL with nothing else on the box, yes. Two installs, a mail server or a caching daemon want 2 GB. RAM is rarely what runs out first: on a 20 GB disk, plugin updates, thumbnails and backups fill the volume before memory becomes the ceiling.

**Does DediOne offer monthly billing?**
Yes, on the Kansas City Global line: $3.50/month for 1 GB, $7.00 for 2 GB, $15.00 for 4 GB, all with a 1 Gbit/s port and unmetered traffic. The $12.99 Los Angeles plan is the yearly one.

**Does Contabo's €4.40 include VAT?**
No. VAT is added at checkout based on your location.

## The rule

Fits in 1 GB, keeping the box a year, lowest cash outlay: DediOne LAX INTL 1C1G at **$12.99/year**. Need 8 GB of RAM now, want monthly billing and can live with 200 Mbit/s: Contabo Cloud VPS 4 at **€4.40/month** for the first 24 months. Want hourly billing and the freedom to destroy the box on Friday: Hetzner CPX02 at €5.49/month, capped at the monthly price.

Two things to do before either order. Check DediOne's stock counter on the exact tier you want, because it reads zero without warning. Put Contabo's month-25 renewal date in your calendar, because the second price is the one that decides whether the deal was good.

👉 [Start with DediOne's $12.99/year Los Angeles 1 GB plan](https://dedione.com/aff.php?aff=786)
