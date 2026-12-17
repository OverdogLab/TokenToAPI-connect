# Draft investigation: model compatibility after Connect setup

Status: investigation only. Reported failures have not yet been reproduced. This draft records work for review and is not a fix or release.

## Report

A user reports that configured models cannot import or paste images, that some model effort controls cannot be changed, and that the Codex effort slider animation and Fast/Ultra controls differ from the native experience. The affected client, operating system, versions, model IDs, and exact steps are still needed. Kendrick supplied screenshots showing the Codex slider at Ultra.

## Existing behavior to investigate

- Connect builds a Codex model catalog from gateway metadata and profiles. When image support is unknown or gateway metadata is invalid, the adapter warns and configures text-only input. Inspect the generated catalog and the warning before attributing the failure to a specific layer.
- Some existing profiles already list image input and Ultra. Verify catalog precedence, selected model, effort persistence, and what the installed client reads after restart.
- The slider and its animation are rendered by the client. Check client version, settings, reduced motion, provider compatibility, and supported controls before changing metadata. Confirm Fast mode request handling independently of effort selection.
- Check refresh, reimport, upgrade, backup and restore with existing configurations. Never advertise a capability solely to enable a control.

## Acceptance checks

- Reproduce on the reported client and OS, recording versions and affected models. Test upload and clipboard paste separately with an image-capable route, and verify the actual response.
- Compare the gateway manifest, generated catalog and native client model picker. Test supported and unsupported image inputs and all verified reasoning levels, including Ultra where available. Verify selections reach the gateway and remain correct after restart and reimport.
- Test Fast mode only for routes that support it. Record slider behavior and animation differences across supported clients and accessibility settings.
- Add targeted regression coverage for each reproduced fault and document any client-owned limitation. Coordinate capability metadata with the gateway draft.
