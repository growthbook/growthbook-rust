# GrowthBook Rust SDK

![Status](https://github.com/growthbook/growthbook-rust/actions/workflows/ci.yml/badge.svg?branch=main)
[![Crates.io](https://img.shields.io/crates/v/growthbook-rust)](https://crates.io/crates/growthbook-rust)
[![Docs](https://docs.rs/growthbook-rust/badge.svg)](https://docs.rs/growthbook-rust)

> [!NOTE]
> This repo was originally developed by the [community](https://github.com/will-bank/growthbook-rust-sdk) and later adopted by GrowthBook.

The official GrowthBook SDK for Rust. This crate provides an easy way to integrate feature flagging and experimentation into your Rust applications.

## Installation

[dependencies]
growthbook-rust = "0.2.1"

Use the `GrowthBookClientBuilder` to create a client instance. This supports auto-refreshing features, caching, and callbacks.

```rust
use growthbook_rust::client::GrowthBookClientBuilder;
use std::time::Duration;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = GrowthBookClientBuilder::new()
        .api_url("https://cdn.growthbook.io".to_string())
        .client_key("sdk-key".to_string())
        .ttl(Duration::from_secs(60)) // Cache TTL
        .auto_refresh(true) // Enable background updates
        .refresh_interval(Duration::from_secs(30))
        .build()
        .await?;

    Ok(())
}
```

### Checking Features

You can check if a feature is enabled or get its value.

```rust
// Simple check
if client.is_on("my-feature", None) {
    println!("Feature is enabled!");
}

// Get typed value
let value = client.feature_result("my-config", None).value_as::<String>()?;
```

### Context & Attributes

You can set global attributes that apply to all evaluations, and override them per-check.

```rust
use std::collections::HashMap;
use growthbook_rust::model_public::{GrowthBookAttribute, GrowthBookAttributeValue};

// Global attributes
let mut global_attrs = HashMap::new();
global_attrs.insert("tenantId".to_string(), GrowthBookAttributeValue::String("123".to_string()));

let client = GrowthBookClientBuilder::new()
    .api_url(api_url)
    .client_key(sdk_key)
    .attributes(global_attrs)
    .build()
    .await?;

// Per-check attributes (merged with global)
let mut user_attrs = Vec::new();
user_attrs.push(GrowthBookAttribute::new("userId".to_string(), GrowthBookAttributeValue::String("456".to_string())));

if client.is_on("my-feature", Some(user_attrs)) {
    // ...
}
```

## Evaluator Only

The `client` feature is on by default. It adds `GrowthBookClient`, which fetches, caches and refreshes the features over HTTP, and it pulls in Tokio, reqwest and the decryption crates. If your application fetches the features payload itself, build only the evaluator:

```toml
[dependencies]
growthbook-rust = { version = "0.4", default-features = false }
```

`growthbook::GrowthBook` then evaluates the features from the JSON payload you pass in. Encrypted payloads are not decrypted without the client, and the `tracing` feature implies `client`.

```rust
use std::collections::HashMap;

use growthbook_rust::dto::GrowthBookResponse;
use growthbook_rust::growthbook::GrowthBook;
use growthbook_rust::model_public::SavedGroup;

// `body` is the features JSON your application fetched
let response: GrowthBookResponse = serde_json::from_str(&body)?;
let saved_groups: HashMap<String, SavedGroup> = response
    .saved_groups
    .as_ref()
    .and_then(|groups| groups.as_object())
    .map(|groups| groups.iter().map(|(id, group)| (id.clone(), SavedGroup::from(group))).collect())
    .unwrap_or_default();

let growthbook = GrowthBook {
    forced_variations: response.forced_variations,
    features: response.features.unwrap_or_default(),
    attributes: None,
    sticky_bucket_service: None,
    saved_groups,
};

if growthbook.check("my-feature", &None).on {
    // ...
}
```

## Tracking Callbacks

You can subscribe to events for tracking and analytics.

```rust
let client = GrowthBookClientBuilder::new()
    // ...
    .on_feature_usage(Box::new(|key, result| {
        println!("Feature '{}' evaluated: {:?}", key, result.value);
    }))
    .on_experiment_viewed(Box::new(|experiment_result| {
        // Track experiment impression
        println!("Experiment viewed: {}", experiment_result.key);
    }))
    .build()
    .await?;
```

## Configuration

The SDK can also be configured via environment variables if not explicitly set in the builder:

| Env Var                | Description                                                                    |
|------------------------|--------------------------------------------------------------------------------|
| GB_HTTP_CLIENT_TIMEOUT | Timeout for HTTP requests. Default: 10s                                        |
| GB_UPDATE_INTERVAL     | Interval for auto-refresh (if enabled). Default: 60s                           |
| GB_URL                 | GrowthBook API URL                                                             |
| GB_SDK_KEY             | GrowthBook SDK Key                                                             |

## Refreshing features & Caching

The SDK supports automated feature updates via a background task. This is enabled by default when using `auto_refresh(true)` in the builder.

- **Caching**: Features are cached in memory by default. You can configure the TTL using `.ttl(Duration::from_secs(60))`.
- **Background Sync**: When `auto_refresh` is enabled, a background task periodically fetches features from the API and updates the cache.
- **On Refresh Callback**: You can listen for updates using `.add_on_refresh(...)`.

## Manual Feature Management

If you prefer to manage feature updates manually or want to start with a specific set of features (e.g., from a file or another source), you can disable auto-refresh and provide initial features.

```rust
use serde_json::json;

let features_json = json!({
    "my-feature": {
        "defaultValue": true
    }
});

let client = GrowthBookClientBuilder::new()
    .api_url(api_url)
    .client_key(sdk_key)
    .auto_refresh(false) // Disable background sync
    .features_json(features_json)? // Set features manually
    .build()
    .await?;

// You can manually refresh features later (logs on failure)
client.refresh().await;
// ...or observe the error yourself:
client.try_refresh().await?;
```

## Encrypted Features

If you are using encrypted features, you can provide the decryption key to the builder.

```rust
let client = GrowthBookClientBuilder::new()
    .api_url(api_url)
    .client_key(sdk_key)
    .decryption_key("your-decryption-key".to_string())
    .build()
    .await?;
```

## Sticky Bucketing

The SDK supports Sticky Bucketing to ensure users persist in their assigned variations, even if the user session changes or targeting conditions update.

### Using the Default In-Memory Service

For simple applications where persistence across restarts is not required (or for testing), you can use the built-in `InMemoryStickyBucketService`.

```rust
use std::sync::Arc;
use growthbook_rust::sticky_bucket::InMemoryStickyBucketService;

let sticky_service = Arc::new(InMemoryStickyBucketService::new());

let client = GrowthBookClientBuilder::new()
    .api_url(api_url)
    .client_key(sdk_key)
    .sticky_bucket_service(sticky_service)
    .build()
    .await?;
```

### Custom Sticky Bucket Implementation

For production use cases requiring durable storage (Redis, Database, LocalStorage, etc.), you should implement the `StickyBucketService` trait.

```rust
use std::collections::HashMap;
use growthbook_rust::sticky_bucket::StickyBucketService;
use growthbook_rust::model_public::GrowthBookAttribute;

#[derive(Debug)]
pub struct MyRedisStickyBucketService {
    // ... connection pool etc.
}

impl StickyBucketService for MyRedisStickyBucketService {
    fn get_assignments(&self, attribute_name: &str, attribute_value: &str) -> Option<HashMap<String, String>> {
        // Fetch from Redis usually returning Key (experiment_key) -> Value (variation_key)
        // ...
        None 
    }

    fn save_assignments(&self, attribute_name: &str, attribute_value: &str, assignments: HashMap<String, String>) {
        // Write to Redis
        // ...
    }

    fn get_all_assignments(&self, attributes: &HashMap<String, GrowthBookAttribute>) -> HashMap<String, String> {
         // Batch fetch all assignments for the given user attributes
         HashMap::new()
    }
}
```
## Payload Reduction

For server-side rendering, `growthbook_rust::payload` can shrink a decrypted
features payload before you bootstrap a client SDK with it. Pass only the
attributes you know on the server: conditions on them are decided and removed,
and anything still undecided stays for the client to evaluate.

```rust
use growthbook_rust::payload::{prune_condition, reduce_payload, PayloadFilters, ReducePayloadOptions};
use serde_json::json;

let options = ReducePayloadOptions {
    // Keep only what matches every filter
    include: PayloadFilters { projects: Some(vec![json!("mobileProjectId")]), ..Default::default() },
    ..Default::default()
};
let bootstrap_payload = reduce_payload(&payload, &json!({ "userId": "123" }), &options);

// Or reduce a single condition: `true`, `false`, or what is left undecided
let condition = prune_condition(&json!({ "id": "123" }), &json!({ "id": "123", "country": "US" }), &json!({}));
assert_eq!(condition, json!({ "country": "US" }));
```
