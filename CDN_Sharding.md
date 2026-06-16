# CDN and Database Sharding Concepts

This document explains the core concepts behind Content Delivery Networks (CDNs) and database sharding, how they help scale systems, and when to apply each technique.

## Content Delivery Network (CDN)

### What is a CDN?

A Content Delivery Network is a distributed network of edge servers that store and serve cached copies of static or semi-static content close to users.

### Why use a CDN?

- Reduce latency by serving content from an edge location near the user.
- Decrease the load on origin servers.
- Improve availability with multiple redundant edge servers.
- Offload static assets and media delivery to a specialized network.

### What content is typically served through a CDN?

- Images, videos, fonts, CSS, and JavaScript files.
- API responses or generated HTML when using edge caching.
- Downloads, software packages, large media files.

### CDN architecture

- Origin server: the source of truth for content.
- Edge servers: distributed cache nodes that serve content to users.
- DNS routing and load balancing: direct requests to the nearest or best-performing edge.
- Cache invalidation: update or remove stale content when the origin changes.

### CDN benefits

- Faster page load times.
- Lower bandwidth and compute costs at origin.
- Better resilience during traffic spikes or DDoS attacks.
- Global reach without building your own global infrastructure.

### CDN trade-offs

- Cache invalidation complexity for dynamic or frequently changing content.
- Additional cost compared to serving everything from a single origin.
- Some content may not be cacheable due to personalization or real-time requirements.

## Database Sharding

### What is database sharding?

Sharding is the process of splitting a large database into smaller, faster, more manageable pieces called shards.

A shard is a subset of the data, usually partitioned by a specific key, such that each shard operates as an independent database instance.

### Why shard a database?

- Scale write throughput by distributing writes across multiple servers.
- Reduce query latency by containing most queries within a single shard.
- Increase storage capacity beyond the limits of a single node.
- Improve fault isolation, since one shard can fail without taking the entire dataset offline.

### Sharding strategies

- Range-based sharding: split data by value ranges of a shard key (example: user IDs 1-1M, 1M-2M).
- Hash-based sharding: apply a hash to the shard key to distribute records evenly across shards.
- Directory-based sharding: use a lookup table or routing service to map keys to shards.
- Composite or hybrid sharding: combine strategies or add a second-level shard mapping.

### Choosing a shard key

A good shard key should:

- Provide even data distribution across shards.
- Align with query access patterns.
- Avoid creating hot shards or write hotspots.
- Be immutable or rarely changed.

Examples:

- User-based systems: shard by `user_id`.
- Tenant-based SaaS: shard by `tenant_id`.
- Time series: shard by timestamp ranges or time buckets.

### Sharding architecture

- Shard map or routing layer: routes requests to the correct shard based on the shard key.
- Multiple shard instances: each shard holds a subset of data and handles its own queries.
- Optional global metadata store: keeps shard configuration and shard mappings.

### Sharding challenges

- Cross-shard queries and joins become expensive or need application-level coordination.
- Rebalancing shards is difficult when shards become uneven.
- Operational complexity grows with more shards.
- Global transactions and consistency are harder to maintain.

### When to shard?

Shard when:

- A single database instance cannot meet latency or throughput requirements.
- Storage size exceeds the practical limit of one node.
- You need to distribute write load across servers.

Avoid sharding when:

- The dataset is small enough for a single node.
- Simpler scaling options like vertical scaling or read replicas suffice.
- Application queries need frequent cross-partition access.

## CDN vs Database Sharding

### Purpose

- CDN: scale content delivery and reduce latency for static or cached assets.
- Sharding: scale database storage and write throughput for large datasets.

### Layer of the stack

- CDN operates at the edge/caching layer, closer to users and content delivery.
- Sharding operates at the persistence layer inside the data store.

### Common combination

- Use a CDN for serving assets and cached responses.
- Use sharding for scaling the backend database that powers the application.

## Practical considerations

- CDNs are ideal for public-facing static content and cacheable API responses.
- Sharding is best for very large transactional datasets or multi-tenant workloads.
- Both require careful design to avoid introducing new failure modes.

## Summary

CDNs and sharding solve different scaling problems:

- CDN: optimize delivery and latency across geographic regions.
- Sharding: distribute data and load within the database layer.

Together, they can enable a scalable system that delivers content quickly while storing and processing large volumes of data efficiently.
