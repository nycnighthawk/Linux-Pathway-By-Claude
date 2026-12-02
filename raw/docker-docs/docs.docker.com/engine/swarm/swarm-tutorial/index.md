---
{"title": "Getting started with Swarm mode", "url": "https://docs.docker.com/engine/swarm/swarm-tutorial/", "retrieved": "2026-12-02", "license": "Apache-2.0"}
---

# Example iptables rule (order and other tools may require customization)
iptables -I INPUT -m udp --dport 4789 -m policy --dir in --pol none -j DROP
```

## [Next steps](#next-steps) {#next-steps .flex .items-center .gap-2}

Next, you\'ll create a swarm.

[Create a swarm](https://docs.docker.com/engine/swarm/swarm-tutorial/create-swarm/)
