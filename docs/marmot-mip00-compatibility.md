# Marmot MIP-00 Compatibility

This package supports compatibility-first MIP-00 interop for Marmot clients, including the latest Amethyst behavior and legacy KeyPackage migration.

## Supported Kinds

- `10051`: KeyPackage relay list event
- `30443`: Current KeyPackage kind (addressable)
- `443`: Legacy KeyPackage kind (migration compatibility)

## Relay Policy

- Outbox relay remains owner-write only; owner can publish MIP-00 events there.
- Chat relay accepts MIP-00 kinds when `enable-marmot-mip00` is enabled.
- Groups relay allowlist includes MIP-00 kinds when `enable-marmot-mip00` is enabled.
- Existing auth and WoT checks are unchanged.

## Size and Abuse Controls

- `marmot-mip00-max-event-size` (default: `256KB`) applies to MIP-00 kinds.
- This limit is enforced defensively even when other kind-specific size limits are disabled.

## Privacy Guardrail

- Blastr forwarding skips MIP-00 events by default.
- This avoids publishing KeyPackage-related events to external broadcast relays unintentionally.

## Start9 Configuration Keys

- `enable-marmot-mip00` (boolean, default: `true`)
- `marmot-mip00-max-event-size` (number, KB, default: `256`)
