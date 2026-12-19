# RunPod Secure Cloud pricing: what each GPU costs now, why rates keep moving, and the billing rules that catch people out

RunPod's Secure Cloud rates as of December 13, 2026: an RTX 4090 Pod costs **$0.89 per hour** and an H100 SXM **$4.39 per hour**, billed per second with no commitment. Secure Cloud is the tier that runs in T3/T4 data centers, and it prices roughly double RunPod's Community Cloud, where the same RTX 4090 is $0.34/hr. Billing is per second, storage is billed separately, and there have been three price changes in the past month, so the number you see at deploy time is the one that counts.

> **Quick pick:** most people on Secure Cloud want an RTX 4090 at $0.89/hr (24 GB, fine for 7B–13B inference and LoRA work) or an H100 SXM at $4.39/hr (80 GB, for larger fine-tunes). There are no spot instances or savings plans to wait for. The minimum top-up is $10, and you need about one hour of credit for your chosen setup before a Pod deploys. 👉 [see today's Secure Cloud rates on RunPod's pricing page](https://www.runpod.io/pricing?ref=9vs4cwnv)

## Secure Cloud Pod prices (December 13, 2026)

Every Secure Cloud on-demand Pod rate, cross-checked between RunPod's pricing page (stamped "Updated December 3, 2026") and an independent December 13 capture. The console shows the live price when you deploy, and availability varies by region across RunPod's 30+ data center locations.

| GPU | VRAM | Secure Cloud Pod | Serverless (Flex) |
| --- | --- | --- | --- |
| RTX A5000 | 24 GB | $0.27/hr | $0.75/hr |
| RTX 3090 | 24 GB | $0.50/hr | $0.75/hr |
| L4 | 24 GB | $0.69/hr | $0.75/hr |
| A40 | 48 GB | $0.59/hr | $1.22/hr |
| RTX A6000 | 48 GB | $0.69/hr | $1.22/hr |
| L40 | 48 GB | $0.82/hr | $1.89/hr |
| RTX 6000 Ada | 48 GB | $1.09/hr | $1.89/hr |
| L40S | 48 GB | $1.09/hr | $1.89/hr |
| RTX 4090 | 24 GB | $0.89/hr | $1.34/hr |
| RTX 5090 | 32 GB | $1.39/hr | $1.89/hr |
| A100 PCIe | 80 GB | $2.09/hr | $2.99/hr |
| A100 SXM | 80 GB | $2.19/hr | $2.99/hr |
| RTX Pro 6000 | 96 GB | $2.69/hr | $3.69/hr |
| H100 PCIe | 80 GB | $2.89/hr | $5.89/hr |
| H100 NVL | 94 GB | $3.19/hr | – |
| H100 SXM | 80 GB | $4.39/hr | $5.89/hr |
| H200 | 141 GB | $5.29/hr | $6.99/hr |
| B200 | 180 GB | $8.99/hr | $12.19/hr |
| B300 | 288 GB | $9.29/hr | $13.99/hr |

The December 13 capture also listed these Secure Cloud cards, none with a published Serverless rate. The MIG slices are partitioned RTX Pro 6000 instances and are available on Secure Cloud only:

| GPU | VRAM | $/hr |
| --- | --- | --- |
| RTX 4070 Ti | 12 GB | $0.50 |
| RTX 4080 / 4080 SUPER | 16 GB | $0.50 |
| RTX 5080 | 16 GB | $0.59 |
| RTX PRO 4000 | 24 GB | $0.57 |
| PRO 6000 MIG 24 GB | 24 GB | $0.69 |
| RTX PRO 4500 | 32 GB | $0.72 |
| RTX 5000 Ada | 32 GB | $0.83 |
| RTX PRO 5000 | 48 GB | $0.96 |
| PRO 6000 MIG 48 GB | 48 GB | $1.39 |
| MI300X | 192 GB | $2.39 |
| RTX PRO 6000 (workstation) | 96 GB | $2.79 |
| MI350X | 294 GB | $5.49 |
| B300 PC | 288 GB | $9.29 |
| RTX A2000 | 6 GB | $0.50 |

Multi-node Clusters price separately, per GPU-hour: B300 $10.79, B200 $9.59, H200 SXM $6.35, H100 SXM $4.79, A100 SXM $2.15. Reserved Clusters have no public pricing; you contact sales for a quote.

## Why Secure Cloud prices keep moving

Three changes have landed since November 1, tracked by hourly captures of the pricing page:

- **November 12:** a broad increase across the board. A100 SXM went from $1.79 to $2.19, H100 SXM from $3.99 to $4.39, RTX 5090 from $1.19 to $1.39, and RTX A6000, L4, RTX 6000 Ada and RTX Pro 6000 all moved up as well.
- **Late November:** B200 rose from $7.99 to $8.99 and B300 from $8.99 to $10.49.
- **December 3:** B300 fell from $10.49 to $9.29, a 11.4% cut and the first time any Secure Cloud rate has dropped since the run of increases started in late July. B200 held at $8.99. A B300 Pod running around the clock now costs about $1.20 less per hour than it did the week before.

The practical takeaway: treat any rate card, including this one, as a snapshot. RunPod stamps the pricing page with its last update date, and the console shows the live price at deploy. If you're committing serious money to Blackwell capacity (B200 or B300, which have moved three times in a month), get the rate confirmed before you build a plan around it. 👉 [check the current B200 rate on RunPod](https://www.runpod.io/gpu-models/b200?ref=9vs4cwnv)

## Community Cloud: half the price, but shrinking

Community Cloud is a peer-to-peer marketplace of vetted individual hosts, which is why it costs about half of Secure Cloud on the same card:

| GPU | Community Cloud | Secure Cloud |
| --- | --- | --- |
| RTX 4090 | $0.34/hr | $0.89/hr |
| RTX 5090 | $0.69/hr | $1.39/hr |
| L40S | $0.79/hr | $1.09/hr |
| A100 SXM | $1.39/hr | $2.19/hr |
| H100 SXM | $2.69/hr | $4.39/hr |
| H200 | $3.59/hr | $5.29/hr |
| B200 | $5.98/hr | $8.99/hr |

(Prices read December 9, 2026, from a page last updated December 3.)

RunPod's own documentation states that Community Cloud is **no longer accepting new hosts**. Existing capacity stays available, but the pool isn't growing, and reliability varies because you're on individual machines rather than data center hardware. RunPod points Secure Cloud for production workloads and sensitive data; Community Cloud is listed for cost-sensitive work where a variable host is acceptable.

One comparison worth knowing: an H100 SXM on Community Cloud and an RTX Pro 6000 (96 GB) on Secure Cloud both cost $2.69/hr. If your model fits in 96 GB on a single card and you care about where it runs, the Secure Cloud Pro 6000 is the reliability play at the same price. 👉 [compare the H100 SXM rates on RunPod](https://www.runpod.io/gpu-models/h100-sxm?ref=9vs4cwnv)

## Storage and the costs that show up later

Compute and storage bill separately, and storage is where surprise charges come from:

- Container disk: $0.10/GB/month, wiped when the Pod stops.
- Volume disk: $0.10/GB/month while the Pod runs, **$0.20/GB/month while it's stopped**. A 200 GB volume sitting on a stopped Pod for a month costs $40.
- Network volume: $0.07/GB/month under 1 TB, $0.05/GB/month over, $0.14/GB/month for the high-performance tier. It keeps billing while your Pod is off, but it's the cheaper long-term option, and it's what survives a stopped Pod.

A 200 GB model on standard network storage runs $14/month; a 500 GB network volume holding weights and data is about $35/month on the standard tier.

Other rules that affect the bill:

- Billing is per second, settled in 5-minute intervals against a prepaid balance, with no fees for data transfer in or out. A 40-minute job costs 40 minutes.
- The default spend limit is **$80/hour across all resources**. That's generous for one GPU but you'll hit it fast on multi-GPU H100 or B200 setups. The limit rises with account history, or you can ask support to raise it sooner.
- If your balance hits $0, Pods stop and you get two days to top up. Miss that window and Pods without a network volume are terminated, data gone. Container disk contents are lost every time a Pod stops, so keep checkpoints and weights on a volume.
- Minimum top-up is $10, prepaid and non-refundable; there are no refunds or trial credits. Payment runs by credit card, crypto (KYC required) or enterprise invoice over $5,000. No PayPal.
- There are **no spot instances and no savings plans** on Secure Cloud. If you want interruptible capacity at a discount, that's the specific gap Vast.ai fills with its interruptible GPUs; RunPod's rate is fixed but so is the risk.

## Pod or Serverless: the busy-hours rule

Serverless Flex workers cost more per running hour than a Pod but scale to zero between requests. Billing has three phases: cold start (billed, including the time it takes to load a model into GPU memory), execution, and idle time up to the idle timeout, which defaults to 5 seconds before the worker scales down.

The break-even is straightforward arithmetic:

- H100 SXM: Pod $4.39/hr vs Serverless $5.89/hr. Serverless wins whenever your worker is busy less than about **75%** of the hours an always-on Pod would run.
- 96 GB tier: Pod $2.69/hr vs Serverless $3.69/hr. Break-even is about **73%**.

Spiky inference traffic clears that bar easily. A batch job running all day usually doesn't, and an always-on Pod is cheaper per hour for it.

## What real workloads cost

From RunPod's own published examples, at current Secure Cloud rates:

| Workload | GPU | Time | Cost |
| --- | --- | --- | --- |
| LoRA fine-tune, 7B model | RTX 4090 | 3 hrs | $2.07 |
| Fine-tune a 13B model | A100 PCIe | 6 hrs | $8.34 |
| Full fine-tune, 70B, quantized | H100 SXM | 24 hrs | $71.76 |
| Batch inference, 100k requests | L40S Serverless | ~4 hrs billed | ~$7.00 |

## A month of RunPod, on paper

Rates × 720 hours for a Pod running 24/7 all month:

| GPU | 24/7 month |
| --- | --- |
| RTX 4090 | $641 |
| RTX 5090 | $1,001 |
| A100 SXM | $1,577 |
| H100 SXM | $3,161 |
| H200 | $3,809 |
| B200 | $6,473 |

Part-time use changes the picture. At 8 hours a day, 22 days a week (176 hours), an RTX 4090 costs $156.64 on Secure Cloud versus $59.84 on Community Cloud. An H100 SXM costs $772.64 on Secure versus $473.44 on Community, and a Secure RTX Pro 6000 lands at $473.44, the same as the Community H100.

## Which setup fits you

- Experiments and practice on a tight budget: Community Cloud while it still has capacity, or the cheapest Secure cards (RTX 3090 at $0.50, A40 at $0.59).
- Production traffic or anything touching customer data: Secure Cloud, full stop.
- A GPU busy most of the day: an always-on on-demand Pod, right-sized to your model. A 4-bit quantized 70B fits in roughly 35 GB, which is the difference between one card and a multi-GPU setup.
- Bursty inference with idle gaps: Serverless, so you pay nothing overnight.

Before you deploy: confirm the Secure Cloud toggle is on for the card you're pricing, check the live price in the console (the numbers above are a December 13 snapshot and the page changed twice in the last month), and turn on low-balance alerts so a $0 balance doesn't eat a Pod without a network volume. 👉 [load $10 of credit and compare rates on RunPod](https://www.runpod.io?ref=9vs4cwnv)
