# ut-plugin-button-nosale

A `button`-type plugin (ADR-0009 naming: `ut-plugin-{type}-{name}`): adds a
**No Sale** button to the Universal Till sale screen (products panel).

Pressing it runs the till's own **No Sale** (ADR-0279): the entry's
`target_action` is the core action `core:no_sale`, so the till opens the cash
drawer (pulse only, no paper), asks for a manager PIN when the cashier may not
open it, and counts and audits every opening. The plugin only places and
labels the button.

A till older than ADR-0279 does not know core actions: there the button
publishes `button.nosale.pressed` (`plugin_id`, `entry_key`, `label`) as
before, and the bundled `runtime:"wasm"` handler (ADR-0001) only records the
request; it does not open the drawer.

This repo is the reference sample for the `button` canonical type.

## Release
Tag `v<version>` → CI validates the manifest, builds the WASI module,
packages a universal `tar.gz`, publishes to the marketplace and (dev)
auto-approves.
Secrets: `MARKETPLACE_BASE_URL`, `MARKETPLACE_UPLOAD_TOKEN`.
Vars: `AUTO_APPROVE`, `MARKETPLACE_LISTING_ID` (set after first publish).
