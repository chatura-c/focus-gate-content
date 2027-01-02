# Curriculum log

Running log of topics covered, in order. The daily generation job should read this (and
`manifest.json`) before picking a new topic, append a new entry here after publishing, and
occasionally schedule a spaced-repetition re-quiz of an older topic instead of only ever adding
new ones.

Seeded by hand on 2026-08-20 (see `README.md` — seed content, not generated).

## Covered

| # | Date       | Topic                  | id                                 |
|---|------------|-------------------------|-------------------------------------|
| 1 | 2026-08-21 | CAP Theorem              | `2026-08-21-cap-theorem`            |
| 2 | 2026-08-22 | Load Balancing           | `2026-08-22-load-balancing`         |
| 3 | 2026-08-23 | Caching Strategies       | `2026-08-23-caching-strategies`     |
| 4 | 2026-08-24 | Database Replication     | `2026-08-24-database-replication`   |
| 5 | 2026-08-25 | Rate Limiting            | `2026-08-25-rate-limiting`          |
| 6 | 2026-08-20 | Consistent Hashing       | `2026-08-20-consistent-hashing`     |
| 7 | 2026-08-21 | Database Sharding        | `2026-08-21-database-sharding`      |
| 8 | 2026-08-21 | CDNs                      | `2026-08-21-cdns`                   |
| 9 | 2026-08-26 | Message Queues            | `2026-08-26-message-queues`         |
| 10 | 2026-08-26 | Database Indexing        | `2026-08-26-database-indexing`      |
| 11 | 2026-08-27 | Eventual Consistency      | `2026-08-27-eventual-consistency`   |
| 12 | 2026-08-27 | Circuit Breakers          | `2026-08-27-circuit-breakers`       |
| 13 | 2026-08-28 | Idempotency               | `2026-08-28-idempotency`            |
| 14 | 2026-08-28 | API Gateways              | `2026-08-28-api-gateways`           |
| 15 | 2026-08-29 | Backpressure              | `2026-08-29-backpressure`           |
| 16 | 2026-08-29 | Service Discovery         | `2026-08-29-service-discovery`      |
| 17 | 2026-08-30 | Sagas (Distributed Transactions) | `2026-08-30-sagas`           |
| 18 | 2026-08-30 | Leader Election           | `2026-08-30-leader-election`        |
| 19 | 2026-08-31 | Two-Phase Commit (2PC)    | `2026-08-31-two-phase-commit`       |
| 20 | 2026-08-31 | Bloom Filters             | `2026-08-31-bloom-filters`          |
| 21 | 2026-09-01 | Write-Ahead Logging (WAL) | `2026-09-01-write-ahead-logging`    |
| 22 | 2026-09-03 | Distributed Locking       | `2026-09-03-distributed-locking`    |
| 23 | 2026-09-03 | Vector Clocks / Logical Clocks | `2026-09-03-vector-clocks`     |
| 24 | 2026-09-04 | Quorum Reads and Writes  | `2026-09-04-quorum-consensus`       |
| 25 | 2026-09-04 | gRPC vs REST             | `2026-09-04-grpc-vs-rest`           |
| 26 | 2026-09-05 | Consensus with Raft      | `2026-09-05-consensus-raft`         |
| 27 | 2026-09-05 | Gossip and Anti-Entropy Protocols | `2026-09-05-gossip-protocols` |
| 28 | 2026-09-06 | Session Guarantees (Read-Your-Writes & Monotonic Reads) | `2026-09-06-session-guarantees` |
| 29 | 2026-09-06 | Change Data Capture (CDC) and the Outbox Pattern | `2026-09-06-cdc-outbox` |
| 30 | 2026-09-07 | Sharding Key Design       | `2026-09-07-sharding-key-design`    |
| 31 | 2026-09-07 | LSM-Trees vs B-Trees     | `2026-09-07-lsm-vs-btree`           |
| 32 | 2026-09-08 | Merkle Trees for Replica Reconciliation | `2026-09-08-merkle-trees` |
| 33 | 2026-09-08 | Cache Eviction Policies: LRU, LFU, and TTL | `2026-09-08-cache-eviction-policies` |
| 34 | 2026-09-09 | Dead Letter Queues and Poison-Message Handling | `2026-09-09-dead-letter-queues` |
| 35 | 2026-09-09 | Read Repair and Hinted Handoff | `2026-09-09-read-repair-hinted-handoff` |
| 36 | 2026-09-10 | Bulkheads and Resource Isolation | `2026-09-10-bulkheads-resource-isolation` |
| 37 | 2026-09-10 | Tunable Consistency Levels in Practice (ONE/QUORUM/ALL) | `2026-09-10-tunable-consistency-levels` |
| 38 | 2026-09-11 | Multi-Paxos and EPaxos as Contrasts to Raft | `2026-09-11-multi-paxos-epaxos` |
| 39 | 2026-09-11 | Cache Stampede (Thundering Herd) and How to Prevent It | `2026-09-11-cache-stampede` |
| 40 | 2026-09-12 | Multi-Version Concurrency Control (MVCC) and Snapshot Isolation | `2026-09-12-mvcc-snapshot-isolation` |
| 41 | 2026-09-12 | Load Shedding | `2026-09-12-load-shedding` |
| 42 | 2026-09-13 | Tail-Latency Mitigation: Request Hedging and Tied Requests | `2026-09-13-request-hedging` |
| 43 | 2026-09-14 | Anti-Entropy Repair Scheduling: When Read Repair and Hints Aren't Enough | `2026-09-14-anti-entropy-repair-scheduling` |
| 44 | 2026-09-14 | Retries with Exponential Backoff, Jitter, and Retry Budgets | `2026-09-14-retries-backoff-jitter` |
| 45 | 2026-09-15 | Timeouts and Deadline Propagation Across Service Hops | `2026-09-15-timeouts-and-deadline-propagation` |
| 46 | 2026-09-15 | At-Least-Once vs Exactly-Once Delivery and Idempotent Consumers | `2026-09-15-delivery-semantics-and-idempotent-consumers` |
| 47 | 2026-09-16 | Event Sourcing and CQRS | `2026-09-16-event-sourcing-and-cqrs` |
| 48 | 2026-09-16 | Probabilistic Sketches: HyperLogLog and Count-Min Sketch | `2026-09-16-probabilistic-sketches-hll-cms` |
| 49 | 2026-09-17 | CRDTs (Conflict-Free Replicated Data Types) | `2026-09-17-crdts` |
| 50 | 2026-09-17 | Kafka-Style Partitioned Logs, Consumer Groups, and Log Compaction | `2026-09-17-kafka-partitioned-logs` |
| 51 | 2026-09-18 | Materialized View Maintenance and Read-Model Rebuilds | `2026-09-18-materialized-view-maintenance` |
| 52 | 2026-09-18 | Approximate Streaming Quantiles and t-digest | `2026-09-18-streaming-quantiles-tdigest` |
| 53 | 2026-09-19 | Distributed ID Generation (Snowflake-Style IDs) | `2026-09-19-distributed-id-generation` |
| 54 | 2026-09-19 | Distributed Tracing: Spans, Context Propagation, and Sampling | `2026-09-19-distributed-tracing` |
| 55 | 2026-09-20 | Service Meshes: Sidecar Proxies and the Data Plane/Control Plane Split | `2026-09-20-service-meshes` |
| 56 | 2026-09-20 | Blue-Green and Canary Deployments | `2026-09-20-blue-green-canary-deployments` |
| 57 | 2026-09-21 | Three-Phase Commit (3PC) | `2026-09-21-three-phase-commit` |
| 58 | 2026-09-22 | Multi-Region Architectures: Active-Active vs Active-Passive | `2026-09-22-multi-region-active-active-passive` |
| 59 | 2026-09-22 | Chaos Engineering and Fault Injection | `2026-09-22-chaos-engineering` |
| 60 | 2026-09-23 | Backend-for-Frontend (BFF) and API Composition | `2026-09-23-backend-for-frontend` |
| 61 | 2026-09-23 | Feature Flags and Progressive Delivery | `2026-09-23-feature-flags-progressive-delivery` |
| 62 | 2026-09-24 | Connection Pooling | `2026-09-24-connection-pooling` |
| 63 | 2026-09-24 | Realtime Transport Tradeoffs: WebSockets vs Server-Sent Events vs Long Polling | `2026-09-24-realtime-transport-tradeoffs` |
| 64 | 2026-09-25 | Sticky Sessions (Session Affinity) at the Load Balancer | `2026-09-25-sticky-sessions` |
| 65 | 2026-09-25 | Inverted Indexes and Full-Text Search | `2026-09-25-inverted-indexes-full-text-search` |
| 66 | 2026-09-26 | Time-Series Data Storage and Compression | `2026-09-26-time-series-storage` |
| 67 | 2026-09-26 | Geospatial Indexing: Geohashing and Quadtrees | `2026-09-26-geospatial-indexing` |
| 68 | 2026-09-27 | Hot Keys and Hot Partitions: Detection and Mitigation | `2026-09-27-hot-key-mitigation` |
| 69 | 2026-09-27 | Pagination: Offset vs Cursor (Keyset) Approaches | `2026-09-27-pagination-offset-vs-cursor` |
| 70 | 2026-09-28 | API Versioning and Backward Compatibility | `2026-09-28-api-versioning` |
| 71 | 2026-09-28 | Search Relevance Ranking: TF-IDF and BM25 | `2026-09-28-search-relevance-ranking` |
| 72 | 2026-09-29 | Zero-Downtime Schema Migrations (Expand-Contract) | `2026-09-29-schema-migrations-expand-contract` |
| 73 | 2026-09-29 | Multi-Tenancy Architecture Patterns | `2026-09-29-multi-tenancy-patterns` |
| 74 | 2026-09-30 | Database Connection Failover | `2026-09-30-database-connection-failover` |
| 75 | 2026-09-30 | SLOs, SLIs, and Error Budgets | `2026-09-30-slo-sli-error-budgets` |
| 76 | 2026-10-02 | Optimistic vs Pessimistic Concurrency Control | `2026-10-02-optimistic-vs-pessimistic-concurrency` |
| 77 | 2026-10-02 | OLTP vs OLAP and Columnar Storage | `2026-10-02-oltp-vs-olap-columnar-storage` |
| 78 | 2026-10-03 | Transaction Isolation Levels and Anomalies | `2026-10-03-transaction-isolation-levels` |
| 79 | 2026-10-03 | Reliable Webhook Delivery and Verification | `2026-10-03-webhook-delivery` |
| 80 | 2026-10-04 | News Feed Design: Fan-out on Write vs Fan-out on Read | `2026-10-04-fanout-on-write-vs-read` |
| 81 | 2026-10-04 | Leaderboards and Top-K with Sorted Sets | `2026-10-04-leaderboards-sorted-sets` |
| 82 | 2026-10-05 | Object Storage and Presigned URLs | `2026-10-05-object-storage-presigned-urls` |
| 83 | 2026-10-05 | Autoscaling: Reactive, Scheduled, and Predictive | `2026-10-05-autoscaling-strategies` |
| 84 | 2026-10-06 | Distributed Job Scheduling and Delayed Tasks | `2026-10-06-distributed-job-scheduling` |
| 85 | 2026-10-06 | TLS Termination and Mutual TLS (mTLS) | `2026-10-06-tls-termination-mtls` |
| 86 | 2026-10-07 | DNS-Based Routing, TTLs, and GeoDNS | `2026-10-07-dns-geodns-routing` |
| 87 | 2026-10-07 | Envelope Encryption and Key Management (KMS) | `2026-10-07-envelope-encryption-key-management` |
| 88 | 2026-10-08 | Sessions vs JWTs and Token Revocation | `2026-10-08-jwt-sessions-token-revocation` |
| 89 | 2026-10-08 | Batch vs Stream Processing: Lambda and Kappa Architectures | `2026-10-08-batch-vs-stream-processing` |
| 90 | 2026-10-09 | Observability: Metrics, Logs, and the RED/USE Methods | `2026-10-09-observability-red-use` |
| 91 | 2026-10-09 | Graceful Shutdown and Connection Draining | `2026-10-09-graceful-shutdown-connection-draining` |
| 92 | 2026-10-12 | Back-of-the-Envelope Capacity Estimation | `2026-10-12-capacity-estimation` |
| 93 | 2026-10-12 | OAuth 2.0 Authorization Code Flow with PKCE | `2026-10-12-oauth2-pkce` |
| 94 | 2026-10-13 | Deadlocks: Detection, Prevention, and Lock Ordering | `2026-10-13-deadlocks-detection-prevention` |
| 95 | 2026-10-13 | Durable Execution and Workflow Engines | `2026-10-13-durable-execution-workflow-engines` |
| 96 | 2026-10-14 | Health Checks: Liveness, Readiness, and Startup Probes | `2026-10-14-health-checks-liveness-readiness` |
| 97 | 2026-10-14 | Cache Invalidation Strategies: TTL, Event-Driven, and Versioned Keys | `2026-10-14-cache-invalidation-strategies` |
| 98 | 2026-10-15 | The N+1 Query Problem and Batching (DataLoader) | `2026-10-15-n-plus-one-queries-batching` |
| 99 | 2026-10-15 | Clock Skew, NTP, and Why Wall Clocks Can't Order Events | `2026-10-15-clock-skew-ntp-wall-clocks` |
| 100 | 2026-10-16 | Authorization Models: RBAC, ABAC, and Relationship-Based Access (Zanzibar) | `2026-10-16-authorization-rbac-abac-rebac` |
| 101 | 2026-10-16 | Cell-Based Architecture and Limiting Blast Radius | `2026-10-16-cell-based-architecture-blast-radius` |
| 102 | 2026-10-18 | Typeahead Autocomplete: Tries and Precomputed Top-K | `2026-10-18-typeahead-autocomplete-tries` |
| 103 | 2026-10-18 | Deleting Data: Soft Deletes, Tombstones, and Erasure | `2026-10-18-soft-delete-tombstones-erasure` |
| 104 | 2026-10-19 | Designing a URL Shortener: Key Generation and Redirects | `2026-10-19-url-shortener-design` |
| 105 | 2026-10-19 | Tiered Storage: Hot, Warm, and Cold Data | `2026-10-19-tiered-storage-hot-warm-cold` |
| 106 | 2026-10-20 | Designing a Web Crawler: URL Frontier, Politeness, and Deduplication | `2026-10-20-web-crawler-design` |
| 107 | 2026-10-20 | Designing a Chat System: Delivery, Ordering, and Presence | `2026-10-20-chat-system-design` |
| 108 | 2026-10-21 | Designing a Notification System: Fan-out, Preferences, and Delivery | `2026-10-21-notification-system-design` |
| 109 | 2026-10-21 | Ticket Booking: Preventing Double-Booking with Reservations | `2026-10-21-ticket-booking-inventory-reservation` |
| 110 | 2026-10-23 | Video Streaming: Transcoding, Chunking, and Adaptive Bitrate | `2026-10-23-video-streaming-adaptive-bitrate` |
| 111 | 2026-10-23 | Payment System Design: Idempotency, Ledgers, and Reconciliation | `2026-10-23-payment-system-design-ledger` |
| 112 | 2026-10-24 | File Sync Service Design: Chunking, Deduplication, and Delta Sync | `2026-10-24-file-sync-chunking-dedup` |
| 113 | 2026-10-24 | Collaborative Editing: Operational Transformation vs CRDTs | `2026-10-24-collaborative-editing-ot-crdt` |
| 114 | 2026-10-25 | Designing a Distributed Cache: Partitioning, Replication, and Failure Handling | `2026-10-25-distributed-cache-design` |
| 115 | 2026-10-25 | Designing Ride Hailing: Location Updates, Matching, and Dispatch | `2026-10-25-ride-hailing-dispatch-design` |
| 116 | 2026-10-27 | Designing a Key-Value Store: Partitioning, Replication, and Conflict Handling | `2026-10-27-key-value-store-design` |
| 117 | 2026-10-27 | Designing a Metrics Monitoring System: Ingestion, Storage, and Alerting | `2026-10-27-metrics-monitoring-system-design` |
| 118 | 2026-10-28 | Designing a Proximity Service: Nearby Search at Scale | `2026-10-28-proximity-service-design` |
| 119 | 2026-10-28 | Designing a Stock Exchange: Order Book and Matching Engine | `2026-10-28-stock-exchange-matching-engine-design` |
| 120 | 2026-10-29 | Designing Ad Click Aggregation: Exactly-Once Counting at Scale | `2026-10-29-ad-click-aggregation-design` |
| 121 | 2026-10-29 | Designing S3-like Object Storage: Metadata, Data Placement, and Erasure Coding | `2026-10-29-s3-like-object-storage-design` |
| 122 | 2026-10-30 | Designing a Digital Wallet: Atomic Transfers and Reproducible Balances | `2026-10-30-digital-wallet-design` |
| 123 | 2026-10-30 | Designing Nearby Friends: Location Sharing with Pub/Sub | `2026-10-30-nearby-friends-design` |
| 124 | 2026-11-02 | Designing an Email Service: SMTP, Storage, and Search | `2026-11-02-email-service-design` |
| 125 | 2026-11-02 | Designing a Maps Service: Tile Serving and Routing | `2026-11-02-maps-tile-serving-routing-design` |
| 126 | 2026-11-03 | Designing a Distributed Message Queue: Storage, Delivery, and Consumer Offsets | `2026-11-03-distributed-message-queue-design` |
| 127 | 2026-11-03 | Designing a Hotel Reservation System: Date-Range Inventory and Overbooking | `2026-11-03-hotel-reservation-system-design` |
| 128 | 2026-11-04 | Designing a Unique ID Generator: Snowflake-Style IDs | `2026-11-04-unique-id-generator-snowflake` |
| 129 | 2026-11-04 | Designing a News Feed: Fanout on Write vs Read | `2026-11-04-news-feed-design` |
| 130 | 2026-11-05 | Designing a Pastebin: Blob Storage, Expiry, and Key Generation | `2026-11-05-pastebin-design` |
| 131 | 2026-11-05 | Designing Live Comments: Fan-out to Millions of Viewers | `2026-11-05-live-comments-fanout-design` |
| 132 | 2026-11-08 | Designing a Photo Sharing Service: Upload Pipeline, Thumbnails, and Delivery | `2026-11-08-photo-sharing-service-design` |
| 133 | 2026-11-08 | Designing a CI/CD Build System: Job Queues, Isolation, and Caching | `2026-11-08-ci-cd-pipeline-design` |
| 134 | 2026-11-10 | Designing a Food Delivery Service: Order State Machine, Courier Matching, and ETAs | `2026-11-10-food-delivery-design` |
| 135 | 2026-11-10 | Designing a Log Aggregation Pipeline: Collection, Buffering, and Indexing | `2026-11-10-log-aggregation-pipeline-design` |
| 136 | 2026-11-12 | Designing a Recommendation System: Candidate Generation, Ranking, and Feedback Loops | `2026-11-12-recommendation-system-design` |
| 137 | 2026-11-12 | Designing a Multiplayer Game Backend: Authoritative Servers, Tick Rate, and Lag Compensation | `2026-11-12-multiplayer-game-backend-design` |
| 138 | 2026-11-14 | Designing Video Conferencing: WebRTC, SFUs, and Simulcast | `2026-11-14-video-conferencing-design` |
| 139 | 2026-11-14 | Designing an A/B Testing Platform: Assignment, Exposure Logging, and Metrics | `2026-11-14-ab-testing-platform-design` |
| 140 | 2026-11-16 | Designing a Calendar Service: Recurring Events, Time Zones, and Free/Busy | `2026-11-16-calendar-service-design` |
| 141 | 2026-11-16 | Designing Vector Search: Embeddings, ANN Indexes, and Filtering | `2026-11-16-vector-search-design` |
| 142 | 2026-11-17 | Designing a Flash Sale System: Traffic Spikes, Inventory, and Fairness | `2026-11-17-flash-sale-design` |
| 143 | 2026-11-17 | Designing a Distributed File System: Metadata Server, Chunks, and Replication | `2026-11-17-distributed-file-system-design` |
| 144 | 2026-11-18 | Designing a Shopping Cart and Checkout: Persistence, Price Snapshots, and Order Placement | `2026-11-18-shopping-cart-checkout-design` |
| 145 | 2026-11-18 | Designing Usage-Based Billing: Metering, Aggregation, and Invoicing | `2026-11-18-usage-based-billing-design` |
| 146 | 2026-11-20 | Designing a Fraud Detection System: Real-Time Scoring, Features, and Feedback | `2026-11-20-fraud-detection-design` |
| 147 | 2026-11-20 | Designing a Social Graph: Follows, Mutual Friends, and Friend Suggestions | `2026-11-20-social-graph-design` |
| 148 | 2026-11-21 | Designing a Content Moderation Pipeline: Automated Filters, Human Review, and Appeals | `2026-11-21-content-moderation-design` |
| 149 | 2026-11-21 | Designing a Music Streaming Service: Catalog, Chunked Delivery, and Offline Playback | `2026-11-21-music-streaming-design` |
| 150 | 2026-11-22 | Designing an Online Auction System: Bid Ordering, Auto-Extend, and Fair Closing | `2026-11-22-online-auction-design` |
| 151 | 2026-11-22 | Designing Distributed Counters: View Counts, Sharded Writes, and Approximate Totals | `2026-11-22-distributed-counters-view-counts-design` |
| 152 | 2026-11-26 | Designing a Distributed Configuration Service: Versioned Config, Watches, and Safe Rollout | `2026-11-26-distributed-configuration-service-design` |
| 153 | 2026-11-26 | Designing Trending Topics: Sliding Windows, Heavy Hitters, and Spike Detection | `2026-11-26-trending-topics-design` |
| 154 | 2026-11-27 | Designing an Online Code Judge: Sandboxed Execution, Submission Queues, and Verdicts | `2026-11-27-online-code-judge-design` |
| 155 | 2026-11-27 | Designing a Promo Code System: Redemption Limits, Atomic Claims, and Abuse Prevention | `2026-11-27-promo-code-system-design` |
| 156 | 2026-11-28 | Designing Threaded Comments: Storing, Querying, and Paginating Nested Replies | `2026-11-28-threaded-comments-design` |
| 157 | 2026-11-29 | Designing a Reviews and Ratings System: Aggregates, Fair Ranking, and Abuse Resistance | `2026-11-29-reviews-ratings-system-design` |
| 158 | 2026-11-30 | Designing a Price Alert System: Threshold Indexes, Edge Triggers, and Reliable Notification | `2026-11-30-price-alert-system-design` |
| 159 | 2026-12-01 | Rendezvous Hashing (Highest Random Weight) | `2026-12-01-rendezvous-hashing` |
| 160 | 2026-12-01 | Distributed Snapshots: The Chandy-Lamport Algorithm and Checkpoint Barriers | `2026-12-01-distributed-snapshots-chandy-lamport` |
| 161 | 2026-12-02 | Linearizability vs Serializability (and Strict Serializability) | `2026-12-02-linearizability-vs-serializability` |
| 162 | 2026-12-02 | LSM Compaction Strategies: Size-Tiered vs Leveled and the Amplification Tradeoff | `2026-12-02-lsm-compaction-strategies` |
| 163 | 2026-12-03 | Hybrid Logical Clocks (HLC) | `2026-12-03-hybrid-logical-clocks` |
| 164 | 2026-12-03 | Cuckoo Filters: Approximate Membership with Deletes | `2026-12-03-cuckoo-filters` |
| 165 | 2026-12-04 | Skip Lists: Probabilistic Ordered Indexes | `2026-12-04-skip-lists` |
| 166 | 2026-12-04 | Erasure Coding vs Replication for Durable Storage | `2026-12-04-erasure-coding-vs-replication` |
| 167 | 2026-12-05 | Chain Replication: Strong Consistency with a Head and a Tail | `2026-12-05-chain-replication` |
| 168 | 2026-12-05 | Failure Detectors: Heartbeats, Timeouts, and Phi Accrual | `2026-12-05-failure-detectors` |
| 169 | 2026-12-06 | Impossibility Results: The Two Generals Problem and FLP | `2026-12-06-flp-and-two-generals` |
| 170 | 2026-12-06 | Byzantine Fault Tolerance: Why 3f+1 Nodes | `2026-12-06-byzantine-fault-tolerance` |
| 171 | 2026-12-07 | Linearizable Reads in Raft: Log Reads, ReadIndex, and Leader Leases | `2026-12-07-raft-linearizable-reads` |
| 172 | 2026-12-07 | Spanner's TrueTime and Commit Wait: External Consistency from Bounded Clocks | `2026-12-07-spanner-truetime-commit-wait` |
| 173 | 2026-12-08 | Percolator: Multi-Row Transactions on a Key-Value Store | `2026-12-08-percolator-transactions` |
| 174 | 2026-12-08 | Flexible Paxos: Trading Election Quorums for Replication Quorums | `2026-12-08-flexible-paxos-quorums` |
| 175 | 2026-12-09 | Viewstamped Replication: Primary-Backup Consensus with Views | `2026-12-09-viewstamped-replication` |
| 176 | 2026-12-09 | Calvin: Deterministic Transaction Ordering Instead of Two-Phase Commit | `2026-12-09-calvin-deterministic-transactions` |
| 177 | 2026-12-10 | Raft Membership Changes: Joint Consensus and Single-Server Changes | `2026-12-10-raft-membership-changes` |
| 178 | 2026-12-11 | Two-Phase Locking (2PL): Pessimistic Serializability | `2026-12-11-two-phase-locking` |
| 179 | 2026-12-11 | Group Commit: Amortizing fsync Across Transactions | `2026-12-11-group-commit` |
| 180 | 2026-12-15 | ARIES Crash Recovery: Analysis, Redo, and Undo | `2026-12-15-aries-crash-recovery` |
| 181 | 2026-12-15 | Shadow Paging and Copy-on-Write B-Trees | `2026-12-15-shadow-paging-cow-btrees` |
| 182 | 2026-12-16 | Buffer Pool Management: Page Caching, Replacement, and Dirty-Page Flushing | `2026-12-16-buffer-pool-management` |
| 183 | 2026-12-16 | Multiple-Granularity Locking: Intention Locks and Lock Escalation | `2026-12-16-multiple-granularity-locking` |
| 184 | 2026-12-17 | Join Algorithms: Nested Loop, Hash Join, and Sort-Merge Join | `2026-12-17-join-algorithms` |
| 185 | 2026-12-17 | B-Tree Concurrency: Latch Crabbing and B-link Trees | `2026-12-17-btree-latch-crabbing` |
| 186 | 2026-12-18 | Cost-Based Query Optimization: Cardinality Estimation and Join Ordering | `2026-12-18-cost-based-query-optimization` |
| 187 | 2026-12-18 | Query Execution Models: Volcano Iterators, Vectorization, and Compiled Queries | `2026-12-18-query-execution-models` |
| 188 | 2026-12-19 | Serializable Snapshot Isolation (SSI): Detecting Dangerous rw-Antidependencies | `2026-12-19-serializable-snapshot-isolation` |
| 189 | 2026-12-19 | MVCC Version Storage and Garbage Collection: Heap Versions, Undo Logs, and Vacuum | `2026-12-19-mvcc-version-storage-gc` |
| 190 | 2026-12-20 | External Merge Sort: Sorting Data Bigger Than Memory | `2026-12-20-external-merge-sort` |
| 191 | 2026-12-20 | Distributed Joins: Shuffle, Broadcast, and Data Skew | `2026-12-20-distributed-joins-shuffle` |
| 192 | 2026-12-21 | Executing GROUP BY: Hash Aggregation vs Sort Aggregation | `2026-12-21-hash-vs-sort-aggregation` |
| 193 | 2026-12-21 | Data Skipping: Zone Maps, Min/Max Statistics, and Partition Pruning | `2026-12-21-zone-maps-data-skipping` |
| 194 | 2026-12-22 | Bitmap Indexes: Bit Vectors, Boolean Filters, and Compression | `2026-12-22-bitmap-indexes` |
| 195 | 2026-12-22 | Late Materialization in Column Stores | `2026-12-22-late-materialization` |
| 196 | 2026-12-23 | Predicate and Projection Pushdown | `2026-12-23-predicate-projection-pushdown` |
| 197 | 2026-12-23 | Runtime Join Filters: Bloom Filters and Dynamic Partition Pruning | `2026-12-23-runtime-join-filters` |
| 198 | 2026-12-25 | Columnar Encodings: Dictionary, Run-Length, Delta, and Bit-Packing | `2026-12-25-columnar-encodings` |
| 199 | 2026-12-25 | Open Table Formats: ACID Tables on Object Storage (Iceberg and Delta Lake) | `2026-12-25-open-table-formats` |
| 200 | 2026-12-26 | Data Lake File Layout: Partitioning, Small Files, and Z-Ordering | `2026-12-26-data-lake-file-layout` |
| 201 | 2026-12-26 | Separating Storage and Compute in Cloud Data Warehouses | `2026-12-26-storage-compute-separation` |
| 202 | 2026-12-27 | Dimensional Modeling: Facts, Dimensions, and Star Schemas | `2026-12-27-dimensional-modeling-star-schema` |
| 203 | 2026-12-27 | Slowly Changing Dimensions: Keeping History in a Warehouse | `2026-12-27-slowly-changing-dimensions` |
| 204 | 2026-12-28 | Data Pipeline Orchestration: DAGs, Idempotent Tasks, and Backfills | `2026-12-28-pipeline-orchestration-backfills` |
| 205 | 2026-12-28 | Event Time, Windows, and Watermarks in Stream Processing | `2026-12-28-event-time-windows-watermarks` |
| 206 | 2026-12-29 | Schema Evolution: Backward and Forward Compatibility, and Schema Registries | `2026-12-29-schema-evolution-registry` |
| 207 | 2026-12-30 | Stream Joins: Windows, Lookup Tables, and Managed State | `2026-12-30-stream-joins-state` |
| 208 | 2026-12-30 | Serialization Formats: JSON, Protocol Buffers, Avro, and Zero-Copy | `2026-12-30-serialization-formats` |
| 209 | 2026-12-31 | Data Quality: Pipeline Checks, Quarantine, and Data Contracts | `2026-12-31-data-quality-contracts` |
| 210 | 2026-12-31 | Feature Stores: Serving the Same Data to Training and Production | `2026-12-31-feature-stores` |
| 211 | 2027-01-01 | Model Serving: Batch vs Online Inference, Dynamic Batching, and Safe Rollout | `2027-01-01-model-serving` |
| 212 | 2027-01-01 | Retrieval-Augmented Generation (RAG): Chunking, Hybrid Search, and Grounded Answers | `2027-01-01-retrieval-augmented-generation` |
| 213 | 2027-01-02 | LLM Serving: Tokens, the KV Cache, and Continuous Batching | `2027-01-02-llm-serving-kv-cache-batching` |
| 214 | 2027-01-02 | AI Agents: Tool Calls, Loops, and Guardrails | `2027-01-02-ai-agents-tool-calling` |

## Repetitions (spaced re-quizzes, not new concepts)

| Date       | Concept re-quizzed | New file                            | Notes |
|------------|--------------------|-------------------------------------|-------|
| 2026-09-02 | CAP Theorem (orig. `2026-08-21-cap-theorem`) | `2026-09-02-cap-theorem-review` | Same lesson text, fresh questions covering the CAP definition of availability, AP reconciliation, PACELC, and per-request quorum tuning. |
| 2026-09-13 | Consistent Hashing (orig. `2026-08-20-consistent-hashing`) | `2026-09-13-consistent-hashing-review` | Same lesson text, fresh questions covering the naive-modulo failure mode, virtual nodes, removal behavior, and real-world users of the technique. |
| 2026-09-21 | Database Replication (orig. `2026-08-24-database-replication`) | `2026-09-21-database-replication-review` | Same lesson text, fresh questions covering replication's purpose, semi-synchronous acking, split-brain, read-scaling rationale, and the synchronous write ordering. |
| 2026-11-26 | Database Sharding (orig. `2026-08-21-database-sharding`) | `2026-11-26-database-sharding-review` | Same lesson text, fresh questions covering range-partition hotspots, replication vs sharding, tenant-based shard keys, scatter-gather, and the scale-up-then-shard progression. |
| 2026-12-10 | Rate Limiting (orig. `2026-08-25-rate-limiting`) | `2026-12-10-rate-limiting-review` | Same lesson text, fresh questions covering leaky bucket for burst-intolerant downstreams, sliding window log memory cost, token bucket capacity vs long-run rate, sliding window counter weighting, and the fixed-window boundary burst. |
| 2026-12-20 | Circuit Breakers (orig. `2026-08-27-circuit-breakers`) | `2026-12-20-circuit-breakers-review` | Same lesson text, fresh questions covering failed half-open trials, slowness as a cascade trigger, fallbacks while open, the open state, and threshold/window tuning. |
| 2026-12-29 | Message Queues (orig. `2026-08-26-message-queues`) | `2026-12-29-message-queues-review` | Same lesson text, fresh questions covering crash-before-ack redelivery, idempotent consumers, topic vs competing consumers, sustained overload, and retry limits with a DLQ. |

Note: 2026-08-22 through 2026-08-25 were already filled by hand-seeded content (see `README.md`),
so this run's topics were scheduled for 2026-08-26, the next open date, rather than colliding with
an existing `date` already present in `manifest.json`. Same reasoning applies to 2026-08-27 through
2026-09-05 above — each was the next open date as of its respective run (this keeps a stable
~4-5 day gap between a run's real calendar date and the `date` it assigns, rather than the gap
growing further). The 2026-09-05 topics were generated on the 2026-08-31 run, the 2026-09-06
topics were generated on the 2026-09-01 run, the 2026-09-07 topics were generated on
the 2026-09-02 run, the 2026-09-08 topics above were generated on the 2026-09-03 run, the
2026-09-09 topics were generated on the 2026-09-04 run, the 2026-09-10 topics were
generated on the 2026-09-05 run, and the 2026-09-11 topics were generated on the 2026-09-06 run,
and the 2026-09-12 topics were generated on the 2026-09-07 run, and the 2026-09-13 topics were
generated on the 2026-09-08 run, and the 2026-09-14 topics were generated on the 2026-09-09 run,
and the 2026-09-15 topics were generated on the 2026-09-10 run, and the 2026-09-16 topics were
generated on the 2026-09-11 run, and the 2026-09-17 topics were generated on the 2026-09-13 run,
and the 2026-09-18 topics were generated on a second 2026-09-13 run, and the 2026-09-19
topics were generated on the 2026-09-14 run, and the 2026-09-20 topics were generated on
the 2026-09-15 run, and the 2026-09-21 topics were generated on the 2026-09-18 run, and
the 2026-09-22 topics were generated on the 2026-09-19 run, and the 2026-09-23 topics
were generated on the 2026-09-20 run, and the 2026-09-24 topics were generated on the
2026-09-21 run, and the 2026-09-25 topics were generated on the 2026-09-22 run, and
the 2026-09-26 topics were generated on the 2026-09-23 run, and the 2026-09-27 topics were generated on the 2026-09-25 run, and the 2026-09-28 topics were generated on the 2026-09-27 run, and the 2026-09-29 topics were generated on the 2026-09-29 run (same day, no backlog gap), and the 2026-09-30 topics were generated on the 2026-09-30 run (same day, no backlog gap).

## Candidate next topics

Not yet covered — the generation job should pick from here (or an equally well-established
system-design concept not listed) before repeating anything above:

- (list exhausted — pick the next natural well-established concept)

Note: schema migrations (expand-contract pattern), previously listed here as an example, is now
covered by #72 (`2026-09-29-schema-migrations-expand-contract`).

Note: database connection failover, previously listed here as an example, is now covered by #74
(`2026-09-30-database-connection-failover`).

Note: hot-key mitigation is now covered by #68 (`2026-09-27-hot-key-mitigation`).

Note: time-series storage and geospatial indexing, previously listed here, are now covered by
#66 (`2026-09-26-time-series-storage`) and #67 (`2026-09-26-geospatial-indexing`).

Note: write-behind/write-through caching, originally listed here, turned out to already be
covered in reasonable depth by #3's lesson (`2026-08-23-caching-strategies` covers cache-aside,
write-through, and write-back); dropped as a candidate rather than generated as a near-duplicate.

## How to append

After publishing a new `topics/<id>.json` and updating `manifest.json`, add a new row to the
"Covered" table above (next `#`, its date, title, and id). If the day's topic was a
spaced-repetition re-quiz of an existing concept rather than a new one, note that in this file
instead of adding a duplicate row for the same underlying concept.
