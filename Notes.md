# Project Notes

> Engineering decisions, challenges, lessons learned, and production considerations.

## 1. Design Decisions & Trade-offs

What architecture and technology choices did I make, and why?

- **Key Decisions:** TODO
- **Alternatives Considered:** TODO
- **Trade-offs (cost, security, scalability):** TODO

## 2. Issues & Troubleshooting

What problems did I encounter, and how did I resolve them?

### Issue: Containerd could authenticate with GHCR and retrieve image metadata, but actual image layer downloads remained stuck at 0B.
- - Disabled HTTP/2 in containerd, forcing HTTP/1.1.
- Identified IPv6 connectivity failures during Ubuntu package downloads.
- Temporarily disabled IPv6 on worker4's external interfaces and forced APT to use IPv4.
Result: Worker4 successfully downloaded and started the storefront container.

- ### Issue: The storefront container started but failed its readiness checks because Prisma could not resolve the Supabase database hostname
- Confirmed worker4 could resolve the hostname, but pods could not.
- Verified CoreDNS, Flannel configuration, Tailscale connectivity and IP forwarding.
- Used tcpdump to trace DNS requests and responses.
- Discovered that the control plane was missing Flannel routes to remote worker pod subnets.
- DNS requests reached CoreDNS successfully, but responses were incorrectly routed through a different interface instead of flannel.1.
- Recreated the control plane's Flannel pod, restoring cross-node connectivity.

- ### Issue: [Title]
- **Problem / Error:** TODO
- **Root Cause:** TODO
- **Troubleshooting & Fix:** TODO
- **Verification:** TODO

## 3. Lessons Learned

What did I learn from building and troubleshooting this project?

- **Technical Concepts & Skills:** TODO
- **Key Discoveries:** TODO
- **What I'd Do Differently:** TODO

## 4. Production Readiness & Improvements

What would I change if this supported real production traffic?

- **Reliability & High Availability:** TODO
- **Security & Access Control:** TODO
- **Monitoring & Operations:** TODO
- **Scalability & Cost Optimization:** TODO

## 5. Key Takeaways

What are the most important engineering insights from this project?

- TODO
