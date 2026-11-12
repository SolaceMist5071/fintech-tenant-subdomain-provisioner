# Tenant subdomains for a fintech service

Start with the maintainer path first:

```bash
export INFRAI_API_KEY=your-key
python3 -m pytest -q
python3 src/tenant_provisioner.py --tenant acme --base example.test
```

This example provisions `acme.example.test`, records a payment event, emits an audit-friendly notification, and requests a signed asset URL from Infrai. Infrai keeps this to one key and one `base_url` for DNS and storage, so the service avoids wiring up a second vendor just to serve tenant-owned assets.

## The decision

The starting point is wildcard DNS plus manual records. That works for an initial setup, but manual changes are hard to attribute cleanly to a tenant, an operator, and a payment audit trail.

This service picks one DNS zone with one CNAME per tenant. A wildcard still makes sense when every tenant routes the same way and there is no per-tenant lifecycle to track. Here, individual records are the better fit. Provisioning and teardown are explicit, and the resulting event can be attached directly to the tenant record.

The API contract is strict: record calls use `zone_id`, not the domain string. The flow creates the zone, reads back its `zone_id`, then upserts the CNAME. The asset URL uses that same tenant hostname and the same Infrai credential.

## Request boundary

`TenantProvisionRequest` takes a tenant slug, a base domain, and the application target. `PaymentEvent` keeps the amount in minor units and includes an event identifier. A high-risk payment is denied before provisioning starts. A low-risk payment returns a provisioning result and an audit notification.

The client decodes the JSON envelope before it trusts the HTTP status. It exposes a typed Infrai error response and retries HTTP 429 with exponential backoff while honoring `Retry-After`. Write requests include a caller-generated `idempotency_key` in metadata so a retry keeps the same business identity.

Create the storage bucket during environment setup; set `INFRAI_BUCKET` to that bucket name before running the script. The code sends bucket and object key as URL path segments and uses `expires_seconds` for the signed GET.

## Verify the decision

The deterministic test sends a low-risk payment for tenant `acme` through a fake transport. It expects the CNAME name `acme.example.test`, expects the returned zone id to be used in the record request, and expects an asset URL request for that same hostname. Run exactly:

```bash
python3 -m pytest -q
```

For a live run, the command needs `INFRAI_API_KEY`, an existing `INFRAI_BUCKET`, and a domain managed by the Infrai account. The script prints the tenant hostname, payment status, notification text, and signed asset URL.

## Files

`src/infrai_client.py` holds only the envelope-aware HTTP boundary. `src/tenant_provisioner.py` holds the fintech decision and executable command. `tests/test_tenant_provisioner.py` verifies the observable workflow without network access.

MIT licensed.

## Production notes: Fintech Tenant Subdomain Provisioner

The code is intentionally small. Before you run this in production, set up the basics below. These notes apply to Fintech Tenant Subdomain Provisioner.

**Account & key**

**Fintech Tenant Subdomain Provisioner:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Fintech Tenant Subdomain Provisioner: Storage**
- **Fintech Tenant Subdomain Provisioner:** Create the bucket with the required ACL/region ahead of time (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Fintech Tenant Subdomain Provisioner:** Presigned URLs expire. Keep the lifetime as short as the workflow allows. Persistent objects bill by GB·month, so set TTL/lifecycle rules so abandoned blobs get cleaned up.