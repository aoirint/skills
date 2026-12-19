# Visual Documentation Assets

Use this reference when a repository adds or reorganizes diagrams, icons, screenshots, or renderer-specific image
fallbacks. Do not make `diagrams/` or `screenshots/` a top-level documentation concern merely because an asset has
that format. Place it by the responsibility it serves and the lifecycle that changes it.

## Place content and procedures separately

- **Domain or architecture content:** owns the game/platform facts or product-design facts a diagram explains. Link
  to the release asset when it is user-facing; the drawing must not become a second source of those facts.
- **Assets:** Keep package-specific visuals and renderer fallbacks with the
  package files (for example, under `packaging/`). Keep shared visual sources
  in an asset directory (for example, `assets/`). Follow any layout required by
  the package host.
- **Operations:** owns a shared procedure that applies across several assets, such as a renderer invocation, image
  conversion policy, capture environment, or validation matrix. An asset-specific guide may stay beside its
  source and link to this shared operation instead of duplicating it.

A captured screenshot is release material or a user-facing example, not a domain or architecture fact and not an
editable diagram. Do not give it an authoring guide unless capture conditions, redaction, transformation, or
compatibility validation are recurring maintenance work.

## Create directories only for an owned question

Put shared diagram tooling and procedures under `docs/operations/`, not in a
top-level `docs/diagrams/` directory.

## Package-facing usage

Treat a package host's Markdown renderer as a distinct release consumer. Verify its URL or archive-path behavior and
asset availability separately from the repository README. A package README may reference a stable repository-hosted
fallback when the host supports it; package a copied image only when the host contract requires it. This choice must
not create a second editable source.

## Rollout rule

Use `rollout-workflow` only after the primary repository has validated each asset's responsibility-based placement.
Copy a directory, source/derivative procedure, or package fallback to a peer only when it has the same responsibility
and lifecycle. Do not create empty categories, relocate a peer's existing assets, or duplicate a fallback merely to
look uniform. Record each different host, renderer, package layout, asset lifecycle, or existing repository convention
as the concrete reason for a narrow peer-specific variation.
