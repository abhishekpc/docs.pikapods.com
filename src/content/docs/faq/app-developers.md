---
title: For App Developers
description: "How PikaPods picks new apps, what an app needs to be featured, and how author revenue sharing works."
sidebar:
  order: 3
---

Built a self-hosted app and want it on PikaPods? We're always open to adding more apps to our catalog. This page is for app authors and maintainers. It covers what we look for, how our revenue share works and how to get your app considered.

## Our Long-Term Commitment

When we add an app, we commit to hosting, updating and supporting it for our users for years. People build their workflows and store their data in these apps, so we take that commitment seriously. That makes adding a new app a high bar.

With AI tools, new self-hosted apps appear every day. We prefer apps that will still be maintained in a year's time over apps that may be abandoned a few months after launch. If you released your app only recently, give it some time. Grow your user base and community first. You can still [submit it on our feedback site](#next-steps) early, which helps both of us see whether our users are interested.

## Requirements

New apps are prioritized based on user demand and technical suitability. To be a good fit for PikaPods, your app should:

- **Be open source** under a license that allows commercial hosting. MIT, Apache 2.0, GPL and AGPL all work well.
- **Have an official, unmodified Docker image** that you publish and maintain.
- **Run as a single container** that serves a web interface on one HTTP(S) port. A PostgreSQL or MySQL/MariaDB database is fine, because we provide that alongside the pod.
- **Ship with login enabled by default.** Every pod is reachable from the public internet, so an app that runs without accounts by default would need built-in authentication before we can host it.
- **Be actively developed**, with security issues addressed promptly.
- **Use reasonable resources by design.** Apps built around heavy CPU or bandwidth use, such as video encoding, aren't a good fit.
- **Not have potential for abuse** or for affecting other pods. Proxies and VPNs are examples.
- **Not compete with your own paid hosting service**, unless you actively promote other hosting options too.

## Pricing and Updates

All apps on PikaPods follow the same model, so there are no app-specific agreements:

- **Pricing:** Pods are priced only on the resources allocated: CPU, memory and storage. We don't offer separately priced app packages.
- **Updates:** Every app follows our [standard update process](/faq/apps#updating-apps). Regular updates are tested and rolled out every Monday for releases that are at least 48 hours old. Urgent security fixes are applied as soon as the upstream image is available.

## Revenue Share for App Authors

We share revenue with the authors of apps in our catalog:

- **20% of pod revenue** from your app goes to you.
- You get a **monthly email** with usage stats.
- **Payouts are quarterly** once your balance reaches $50. We pay by PayPal or bank transfer against an invoice.

Written payout terms can be discussed once your app is added to the catalog.

## Next Steps

1. **Submit your app** on our [feedback site](https://feedback.pikapods.com/). Check first whether someone has already suggested it.
2. **Let your community vote for it.** Share the link with your users. Votes are one of the main signals we use to decide what to add next.
3. **Wait for us to reach out,** or [email us](mailto:hello@pikapods.com) once you think your app is ready to be featured on PikaPods.
