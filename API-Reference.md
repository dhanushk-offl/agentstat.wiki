# API Reference

The complete Rust API documentation is on [docs.rs](https://docs.rs/agentstat). This page is a map of the main types and common patterns. The published docs.rs build describes `0.1.0`; check the [source documentation](https://github.com/dhanushk-offl/agentstat/tree/main/src) for unreleased changes.

| Type | Purpose |
| --- | --- |
| `Client` and `ClientBuilder` | Configure HTTP transport, deadlines, local access, and fetch operations |
| `ProviderId` | Select an adapter; its descriptor reports feature and support status |
| `FetchRequest` | Pair provider, credentials, scope, source, and provider configuration |
| `Credentials` | Bearer token, API key, cookie, or no direct credential for an allowed probe |
| `AccountScope`, `ProviderConfig` | Route a fetch to the intended account, workspace, organization, or project |
| `UsageSnapshot` | Normalized `windows`, `balances`, `spend`, metadata, and warnings |
| `AgentStatError` | Typed failures without credential values or remote response bodies |

## One fetch

```rust
let client = agentstat::Client::builder().build()?;
let request = agentstat::FetchRequest::new(
    agentstat::ProviderId::Codex,
    agentstat::Credentials::bearer(token),
);
let snapshot = client.fetch(request).await?;
```

The library does not read environment variables itself in this path. Your application obtains `token` and chooses when to call `fetch`.

## Fetch several accounts

```rust
let results = client.fetch_many(requests).await;
for result in results {
    match result {
        Ok(snapshot) => println!("{:?}: {} windows", snapshot.provider, snapshot.windows.len()),
        Err(error) => eprintln!("fetch failed: {error}"),
    }
}
```

Results remain in input order, and each request has its own `Result`. Reuse one client for pooling. See [Reading Results](https://github.com/dhanushk-offl/agentstat/wiki/Reading-Results) for field semantics and [Credentials and Accounts](https://github.com/dhanushk-offl/agentstat/wiki/Credentials-and-Accounts) for secure routing.

## Custom transport

`ClientBuilder::http_client_builder` configures proxy and TLS behavior. `endpoint_override` deliberately trusts an alternative origin for one provider and accepts HTTPS or loopback HTTP without embedded credentials, fragments, or query parameters. `HttpExecutor` supports custom networking; it receives sensitive requests, so its implementation must respect redirect, retry, body-size, and cancellation behavior. The [usage guide](https://github.com/dhanushk-offl/agentstat/blob/main/docs/usage.md#transport-and-errors) has details.
