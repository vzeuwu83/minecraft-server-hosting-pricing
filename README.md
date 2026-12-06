# CentrixNodes Minecraft hosting: what each plan costs, how much RAM your player count needs, and whether the free 2GB server is enough (full price table)

CentrixNodes sells Minecraft hosting in six fixed plans starting at **$6.90/month** in USD, and runs a separate free tier with 2GB of RAM, 2 vCPU and 10GB of NVMe that costs nothing at all. The free server is the cheapest way to find out whether the panel and the network suit you. The paid plans are what you buy when a world, a modpack or a friend group outgrows 2GB.

What follows is the full price list, the billing-cycle math the order form doesn't do for you, the per-gigabyte value of each tier, and the two or three fields in the configurator that you have to fill in before checkout will unlock.

> **Quick version**
> - Testing, a small friend server, plugin or modpack work: the **free 2GB tier** first.
> - Most people who end up paying: **Minecraft Lite at $6.90/mo** (2GB RAM, 30GB NVMe).
> - Best memory value in the middle of the range: **Minecraft Medium at $11.35/mo** (4GB RAM, 45GB NVMe).
>
> 👉 [Compare the six CentrixNodes Minecraft plans and current prices](https://billing.centrixnodes.net/aff.php?aff=153)

## All six plans, side by side

Every plan runs on AMD Ryzen 9 5950X hardware with on-prem DDoS protection, and the listed prices are "from" prices in USD per month. Storage is SSD NVMe across the board.

| Plan | RAM / Storage | CPU allocation | From (USD/mo) | Order |
| --- | --- | --- | --- | --- |
| Minecraft Lite | 2GB DDR4 / 30GB NVMe | 150% | $6.90 | [Order Lite](https://billing.centrixnodes.net/aff.php?aff=153) |
| Minecraft Medium | 4GB DDR4 / 45GB NVMe | 200% | $11.35 | [Order Medium](https://billing.centrixnodes.net/aff.php?aff=153) |
| Minecraft Massive | 6GB DDR4 / 80GB NVMe | 300% | $17.40 | [Order Massive](https://billing.centrixnodes.net/aff.php?aff=153) |
| Minecraft Ultimate | 8GB DDR4 / 115GB NVMe | 400% | $23.45 | [Order Ultimate](https://billing.centrixnodes.net/aff.php?aff=153) |
| Minecraft Maximum | 16GB DDR4 / 220GB NVMe | 600% | $42.60 | [Order Maximum](https://billing.centrixnodes.net/aff.php?aff=153) |
| Minecraft Business Maximum | 24GB DDR4 / 300GB NVMe | 800% | $61.00 | [Order Business Maximum](https://billing.centrixnodes.net/aff.php?aff=153) |

Two things about that table that the shop page makes easy to misread.

The CPU column is a percentage allocation, not a core count. CentrixNodes doesn't publish how many cores each plan gets or what the percentage is measured against, so use it to rank plans against each other (Business Maximum gets roughly five times the Lite allocation) and don't convert it into "1.5 cores" or "8 cores". If a specific core count matters to your workload, that's a question for their support before you order, not something to infer from the product page.

The seventh option is **Build Your Own Plan!**, a configurator rather than a fixed tier. Its minimum configuration is 1GB RAM, 10GB storage and 1 vCore, still on the Ryzen 9 5950X with on-prem DDoS protection. No price is displayed for custom builds until you configure one, so there's nothing to compare against the table above. If you already know you want something between two tiers, it's worth pricing, but the fixed plans are the only ones with published numbers.

## The free Minecraft server: what 2GB actually gets you

CentrixNodes gives away a Minecraft server with **2 vCPU, 2GB RAM and 10GB NVMe**, and it is not a demo of the paid product. It runs on its own custom in-house panel at `free.centrixnodes.net`, and the official announcement is explicit that free users don't need the standard game panel to access or manage their server. The hardware is repurposed CentrixNodes-owned equipment, not resold capacity from a generic Pterodactyl host.

The feature list is longer than the RAM number suggests: modpack, mod and plugin installers, file management, a built-in VS Code-style editor for configs, world management, Minecraft version management, support for major and lesser-known server APIs, database creation, SFTP access through FileZilla or WinSCP, server statistics and uptime tracking, and optional resource upgrades.

Signing up takes eight steps: go to the free panel, create an account, verify your email, hit "Create Your First Server", pick your Minecraft version and server name, accept the Minecraft EULA, wait for provisioning, then start it and connect with the address you're given.

Where it bites is resource contention. Free hosting runs on a shared-resource, fair-use model, and CentrixNodes states plainly that servers may be stopped after long periods of inactivity so capacity stays available to active users. Servers that stay idle even longer may be moved to off-site storage. They can be restored later without data loss, and you can pull your own off-site backups at any time. The company also warns that performance and availability vary with overall node usage. The free tier is also still labelled **beta**, with the note that some features may contain bugs or need refinement.

Read those limits together and the practical answer is clear. A free 2GB server is fine as a real server for a small group that plays regularly, and excellent for testing a modpack, building a config, or learning the panel before you spend anything. It is a poor fit for a community server that goes quiet for weeks at a time, or for anything where a sudden performance dip would ruin an event. For those, the paid plans are the ones with dedicated allocations.

👉 [Start a free 2GB Minecraft server and try the panel](https://billing.centrixnodes.net/aff.php?aff=153)

## Paying annually saves you exactly nothing

The order form offers four billing cycles, and the totals are pure multiplication. Using Minecraft Lite at $6.90/month as the example:

| Cycle | Charged | Effective monthly |
| --- | --- | --- |
| Monthly | $6.90 | $6.90 |
| Quarterly | $20.70 | $6.90 |
| 6 months | $41.40 | $6.90 |
| Annually | $82.80 | $6.90 |

$6.90 × 3 is $20.70. $6.90 × 6 is $41.40. $6.90 × 12 is $82.80. There is no annual discount, no free month, no percentage off for prepaying. Choosing annual billing hands over twelve months of fees in one payment and buys you the same server you'd get month to month.

That changes the recommendation. Pay monthly or quarterly unless you are certain the server will still be running in a year, because the annual option gives up all your flexibility for zero savings. The only thing it saves is the number of invoices you deal with. If you're testing whether a modpack holds up with your group, monthly is the obvious choice; switching later costs nothing but a new billing cycle.

👉 [Pick a monthly CentrixNodes plan instead of prepaying a year](https://billing.centrixnodes.net/aff.php?aff=153)

## Price per gigabyte: the middle of the range is not linear

Divide each plan's price by its RAM and the lineup stops looking like a smooth ladder.

| Plan | RAM | Price/mo | Per GB |
| --- | --- | --- | --- |
| Lite | 2GB | $6.90 | $3.45 |
| Medium | 4GB | $11.35 | $2.84 |
| Massive | 6GB | $17.40 | $2.90 |
| Ultimate | 8GB | $23.45 | $2.93 |
| Maximum | 16GB | $42.60 | $2.66 |
| Business Maximum | 24GB | $61.00 | $2.54 |

Medium is the value point in the low end at $2.84 per GB. Massive at $2.90 and Ultimate at $2.93 are both worse per gigabyte than the cheaper Medium, which is unusual for a hosting ladder and worth knowing before you assume "one tier up" is a smarter buy.

The per-GB penalty on those two isn't the whole story: Massive and Ultimate also step CPU allocation from 200% to 300% and 400%, and storage from 45GB to 80GB and 115GB. If you need the disk for modpacks and world backups, or the extra allocation for a heavy plugin stack, the step up can still be the right purchase. On memory alone, it's a worse deal than Medium.

Real per-GB savings only reappear at the top: $2.66 at 16GB and $2.54 at 24GB. That's a big jump in absolute cost, so it only makes sense once you've established that 8GB genuinely isn't enough.

## Which plan fits your server

CentrixNodes doesn't publish player limits per plan, and memory isn't the only variable anyway: view distance, plugin count, world size and modpack weight all move the number. Used as rough guidance rather than a spec sheet:

- **Vanilla survival with a handful of friends, or a small plugin server**: Minecraft Lite at $6.90. 2GB with 30GB of NVMe covers a lightly modded world and a small whitelist.
- **A regular group of roughly 5 to 15 players, or a plugin-heavy Paper setup**: Minecraft Medium at $11.35. The 4GB ceiling and 45GB of disk matter more than the raw price gap, and it's the best value per gigabyte until you reach 16GB.
- **Modpacks**: skip straight past Lite. Kitchen-sink packs are memory-hungry at load time, so 6GB (Massive, $17.40) or 8GB (Ultimate, $23.45) is where a modded server actually belongs. Pay the per-GB premium here if the pack is heavy, since a server that stutters during chunk generation is worse than one that costs $6 more.
- **20+ players, multiple worlds, or a public server with plugins and datapacks stacked**: Minecraft Maximum at $42.60 with 16GB and 220GB of storage.
- **A network of servers, or a community that needs headroom**: Business Maximum at $61.00, 24GB and 300GB.

One note for anyone running a public or semi-public server: the fair-use limits that apply to the free tier don't apply to paid plans, which is the main reason to migrate off the free server once your community becomes regular.

## Before you check out

A few concrete things in the order flow that decide whether you get what you expect.

**You can't continue without a server name.** The configurator blocks checkout until the "Name of the server" field is filled, so have your name ready rather than stalling at the last step.

**Pick the server type deliberately.** The type selector lists options such as Sponge (SpongeVanilla), and the product page states that both Java and Bedrock are supported, with modpack and plugin installers built into the panel. Choose the type that matches the software you actually plan to run.

**Centrix Flow Support is free for one month, then $5/month recurring.** It adds premium support for custom software and a dedicated support channel. Useful if you're running something unusual; if you're on a standard Paper or vanilla server, remember it converts to a paid recurring add-on after the first month rather than expiring on its own.

**Free server migration is genuinely free.** The team will move an existing server from another provider to CentrixNodes at no cost. If you're leaving a host you're unhappy with, that removes most of the hassle of switching.

**There's a promo code field, but no publicly listed codes.** The order summary includes a "Promo code" input with an Apply button. As of writing, CentrixNodes doesn't publish any working codes, so treat discount codes you see circulating for similarly named hosts with suspicion and check anything you find against the official checkout before relying on it.

**Refund and cancellation terms aren't published on the product or store pages.** If the ability to cancel and get money back within a set window is part of your decision, ask their support before you pay rather than assuming a policy. They run a Discord where the team answers sizing questions daily, which is also the fastest place to confirm details like core counts or a custom build price.

👉 [Check your chosen plan in the CentrixNodes configurator](https://billing.centrixnodes.net/aff.php?aff=153)

## Common questions

**Is the free server on the same panel as the paid plans?**
No. Free servers live in a separate panel at `free.centrixnodes.net`. The paid plans use the standard game panel with modpack and plugin installers.

**Does CentrixNodes support Bedrock?**
The Minecraft product page lists Java and Bedrock with modpack and plugin installers built into the panel. Exact Bedrock setup details aren't documented on the pages reviewed, so confirm the specific configuration with support if Bedrock is your main use case.

**Can I get more resources on the free server?**
The free panel includes optional resource upgrades. Past a certain point, moving to a paid plan with a dedicated allocation is the better route, which is the path CentrixNodes itself points free users toward.

**Where is the company based?**
CentrixNodes describes itself as built and operated in Buffalo, New York.

## How to decide

Free 2GB tier if you're testing, building, or running a small server with people who play often. Minecraft Lite at $6.90 if you want a paid server with a dedicated allocation for vanilla or light plugins. Minecraft Medium at $11.35 if you have a real group and plugin list, since it's the cheapest memory in the range. Massive or Ultimate only if a modpack or disk usage forces the step up, and Maximum or Business Maximum once your community, not your curiosity, is setting the requirements.

Before paying, do two things: choose monthly billing so you're not prepaying a year at the same unit price, and confirm the refund and cancellation terms with support, because they aren't on the site.

👉 [See all six CentrixNodes Minecraft hosting plans and order](https://billing.centrixnodes.net/aff.php?aff=153)
