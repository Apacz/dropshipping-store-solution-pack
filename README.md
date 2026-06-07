# Dropshipping Store Solution Pack

This package is the parent orchestration bundle for `/solution/dropshipping`.
It intentionally combines the modules that already fit a supplier-backed ecommerce workflow:

- CMS module with website scope for public storefront and integration endpoints.
- CMS module for landing pages, SEO content, policies, FAQs, and campaign content blocks.
- Store module (production registry name: `Store`) for catalog, collections, prices, checkout handoff, offers, and customer order state.
- SCM module (production registry name: `SCM`) for supplier queue, purchase orders, stock exceptions, shipment status, and delivery handoff.
- Documents module (production registry name: `Documents`) for supplier agreements, invoices, return evidence, policy documents, and audit trail.


## Runtime objects included

The pack now includes `types/type_definitions.json` with starter definitions for:

- Dropshipping customer context for storefront, marketplace, delivery, and return support.
- Supplier onboarding projects for catalog source, terms, shipping promises, return policy, and go-live gates.
- Dropshipping exception risks for stock mismatch, supplier delay, shipment exception, return claim, and refund handoff.

The application shell also uses strict route metadata (`path`, `scope`, `entityType`, and `view`) so the pack can be loaded by strict pack import without route/menu warnings.

## Optional install-and-choose integrations

- Supplier catalog import / sync connector.
- Carrier tracking webhook connector.
- Payment sandbox or payment-status connector.
- Accounting export / invoice handoff connector.
- Email notification connector.
- AI content assistant for draft CMS and product copy, with human review.

## CTA direction

Use the package CTA to guide users into an install-and-choose experience:

```text
/package/install-and-choose/Global%20Setting/dropshipping-store-solution-pack.json?solution=dropshipping
```

The solution landing page should frame this as an operator workspace: build the storefront, choose suppliers and integrations, then run catalog, order, returns, and shipment exceptions from one menu.

## Certified sandbox connector packs

The pack now references certified sandbox connector packs for the first provider categories:

- `dropshipping-supplier-catalog-connector-pack`
- `dropshipping-carrier-tracking-connector-pack`
- `dropshipping-payment-status-connector-pack`
- `dropshipping-accounting-export-connector-pack`
- `dropshipping-marketplace-channel-connector-pack`

Each connector pack contains a connector contract, certification evidence, no live credentials, and a human-review-before-live policy.

## Safety and scope

This is a pilot-ready solution pack, not a guarantee of supplier reliability, tax compliance, customs compliance, marketplace approval, payment-provider approval, or consumer-law compliance. Keep live supplier, carrier, payment, and marketplace integrations sandboxed or explicitly certified before production use.
