---
title: "Cloudflare outage on February 20, 2026 (BYOIP prefixes withdrawn)"
link: https://blog.cloudflare.com/cloudflare-outage-february-20-2026/
shared: 2026-11-21
discussed: 2026-11-22
tags: [postmortem, cloudflare, bgp, automation, api-design, blast-radius]
---

# Cloudflare outage on February 20, 2026 (BYOIP prefixes withdrawn)

🔗 [Read it here](https://blog.cloudflare.com/cloudflare-outage-february-20-2026/) · Cloudflare blog, published 21 Feb 2026 · about 6 hours of impact

## Why read it

An automated cleanup task called an API with an empty filter, the API treated "empty" as "everything", and about a quarter of Cloudflare's Bring Your Own IP prefixes were withdrawn from the Internet. It's a short, honest postmortem about automation, API design and blast radius, all things we've touched in our controllers and sharding sessions.

## Questions to think about

- The task called `/v1/prefixes?pending_delete` with no value, and the server returned all prefixes. Where else does "empty means everything" bite? (Hint: an empty Kubernetes label selector matches every object.)
- The change rolled out gradually, which limited the damage. Why was recovery still slow?
- What would a "circuit breaker" for dangerous automation look like in a Kubernetes controller?
- Why was this bug missed in testing, and how would you test "automation that changes user data without explicit input"?

## Takeaways

_Filled in after Sunday's chat._
