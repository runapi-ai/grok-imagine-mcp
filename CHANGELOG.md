# Changelog

## [v0.3.0](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.3.0) - 2026-12-17

### Removed
- Remove `spicy` from Grok Imagine video `motion_style` options in the embedded MCP contract.
  Migration: Use `fun`, `normal`, or omit `motion_style`.
- Remove the retired enable_safety_checker option from the embedded MCP contract.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [v0.2.3](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.2.3) - 2026-11-30

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.


## [v0.2.2](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.2.2) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.2.1](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.2.1) - 2026-10-15

### Changed
- Image-to-video index now accepts 0 or 1, and text-to-image aspect_ratio documents its 1:1 default.


## [v0.2.0](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.2.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.
- Document the enable_pro default of false on text_to_image.
- Depend on @runapi.ai/mcp-core 0.4.5 and send task creation and lookup to each tool's published route.


## [v0.1.14](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.14) - 2026-09-04

### Breaking
- Correct Image 2.0 edit validation to require source_image_urls and aspect_ratio instead of task-based edit fields.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add Image 2.0 text-to-image, segment-map, and segment-backed image editing tools.
- Accept public image_url inputs for Image 2.0 segment-map requests.

### Deprecated
- Deprecate source_task_id for Image 2.0 segment-map requests.
  Replacement: Send image_url instead; source_task_id remains accepted for compatibility.


## [v0.1.13](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.13) - 2026-08-25

### Breaking
- Correct Image 2.0 edit validation to require source_image_urls and aspect_ratio instead of task-based edit fields.
  Migration: Replace source_task_id and mask_indices with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add Image 2.0 text-to-image, segment-map, and segment-backed image editing tools.
- Accept public image_url inputs for Image 2.0 segment-map requests.

### Deprecated
- Deprecate source_task_id for Image 2.0 segment-map requests.
  Replacement: Send image_url instead; source_task_id remains accepted for compatibility.


## [v0.1.12](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.12) - 2026-08-21

### Added
- Add Image 2.0 text-to-image, segment-map, and segment-backed image editing tools.


## [v0.1.11](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.11) - 2026-07-31

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.1.10](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.10) - 2026-07-23

### Changed
- Refresh the generated pricing snapshot for reviewed Preview and Fast video requests.


## [v0.1.9](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.9) - 2026-07-20

### Breaking
- Replace Grok Imagine image-to-video `source_image_urls` with scalar `source_image_url`.
  Migration: Set `source_image_url` to the source image URL when creating an image-to-video task.


## [v0.1.8](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.8) - 2026-07-17

### Changed
- Refresh Grok Imagine MCP contract and pricing data for the Fast video model.

## [v0.1.7](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.7) - 2026-07-16

### Changed
- Refresh the Grok Imagine MCP contract, pricing data slice, tests, and package metadata for the Video 1.5 Preview variant.

## [v0.1.6](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.6) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.5](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.5) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.4](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Publish grok-imagine-mcp v0.1.4.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.3](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Grok Imagine MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.2](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.2) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.1](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.1) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Grok Imagine so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.0](https://github.com/runapi-ai/grok-imagine-mcp/releases/tag/v0.1.0) - 2026-06-24

### Added
- Initial release of the Grok Imagine MCP server: create tasks, poll their status, and check pricing for every Grok Imagine model with a single RunAPI API key.
