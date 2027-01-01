## [1.98.0] - 2027-01-01

### Changed

- Synced icon set with `lucide-static` 1.98.0 (2,553 icons; 13 icons added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.97.0 (2,540 icons; 3 icons added, artwork of 5 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.96.0 (2,537 icons; 8 icons added, artwork of 6 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.95.0 (2,529 icons; 5 icons added, no artwork changes, none removed).

## [1.94.0] - 2026-12-18

### Changed

- Synced icon set with `lucide-static` 1.94.0 (2,524 icons; 1 icon added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.93.0 (2,523 icons; 1 icon added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.92.0 (2,522 icons; 13 icons added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.91.0 (2,509 icons; 3 icons added, no artwork changes, none removed).

## [1.90.0] - 2026-12-12

### Changed

- Synced icon set with `lucide-static` 1.90.0 (2,506 icons; 2 icons redrawn, none added or removed).
- Synced icon set with `lucide-static` 1.89.0 (2,506 icons; 2 icons redrawn, none added or removed).
- Synced icon set with `lucide-static` 1.88.0 (2,506 icons; 4 icons added, no artwork changes, none removed).

## [1.87.0] - 2026-12-04

### Changed

- Synced icon set with `lucide-static` 1.87.0 (2,502 icons; 11 icons added, artwork of 420 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.86.0 (2,491 icons; 1 icon added, artwork of 155 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.85.0 (2,490 icons; 25 icons added, artwork of 7 existing icons changed, none removed).

## [1.84.0] - 2026-11-30

### Changed

- Synced icon set with `lucide-static` 1.84.0 (2,465 icons; 12 icons added,
  artwork of 1 existing icon changed, none removed).

## [1.83.0] - 2026-11-28

### Changed

- Synced icon set with `lucide-static` 1.83.0 (2,453 icons; 16 icons added, artwork of 2 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.82.0 (2,437 icons; 1 icon added, artwork of 27 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.81.0 (2,436 icons; 5 icons added, artwork of 12 existing icons changed, none removed).

## [1.80.0] - 2026-11-26

### Changed

- Synced icon set with `lucide-static` 1.80.0 (2,431 icons; 15 icons added, artwork of 2 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.79.0 (2,416 icons; 2 icons added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.78.0 (2,414 icons; 4 icons added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.77.0 (2,410 icons; 6 icons added, artwork of 5 existing icons changed, none removed).

## [1.76.0] - 2026-11-20

### Changed

- Synced icon set with `lucide-static` 1.76.0 (2,404 icons; 1 icon added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.75.0 (2,403 icons; 2 icons added, artwork of 1 existing icon changed, none removed).
- Synced icon set with `lucide-static` 1.74.0 (2,401 icons; 42 icons added, artwork of 13 existing icons changed, none removed).

## [1.73.0] - 2026-11-14

### Changed

- Synced icon set with `lucide-static` 1.73.0 (2,359 icons; 3 icons added, no artwork changes, none removed).
- Synced icon set with `lucide-static` 1.72.0 (2,356 icons; 6 icons added, artwork of 17 existing icons changed, none removed).
- Synced icon set with `lucide-static` 1.71.0 (2,350 icons; 28 icons added, artwork of 2 existing icons changed, none removed).

## [1.70.0] - 2026-11-07

### Changed

- Synced icon set with `lucide-static` 1.70.0 (2,322 icons; 5 icons added,
  no artwork changes, none removed).
- Stepwise snapshot syncs through `lucide-static` 1.67.0 (2,296 icons; 4 added,
  artwork of 3 defined icons changed), 1.68.0 (2,313; 17 added), and 1.69.0
  (2,317; 4 added) — snapshot tags `lucide-1.67.0` through `lucide-1.69.0`
  carry those states; only this release was published.

## [1.66.0] - 2026-10-31

### Changed

- Synced icon set with `lucide-static` 1.66.0 (2,292 icons; 121 icons added,
  artwork of 24 existing icons modified, none removed).

## [1.61.0] - 2026-10-23

### Added

- Java API for the remaining Lucide customisation knobs:
  `setFill(String)` / `getFill()` (via `--lucide-fill`, default `none`),
  `setStrokeLinecap(LucideLineCap)` / `getStrokeLinecap()` (via
  `--lucide-stroke-linecap`; type-safe with `LucideLineCap.BUTT`, `ROUND`,
  `SQUARE`), and `setStrokeLinejoin(LucideLineJoin)` /
  `getStrokeLinejoin()` (via `--lucide-stroke-linejoin`; type-safe with
  `LucideLineJoin.BEVEL`, `MITER`, `ROUND`). All values inherit into the
  `<vaadin-icon>` shadow DOM under Vaadin 24.x and 25.x alike.
- SVG paint model: default paint attributes are parameterized with CSS
  custom properties on every shape element (`fill` → `--lucide-fill`,
  `stroke-width` → `--vaadin-icon-stroke-width`, plus stroke line cap/line
  join custom properties) instead of relying on the root `<svg>` attributes.
  Shape-level attributes are required because Vaadin 24.x copies only
  `viewBox` and the inner shapes from the source SVG — never the root paint
  attributes — and the fixed fallbacks keep standalone `<img>` usage
  rendering correctly.
- Apache 2.0 `LICENSE` and third-party `NOTICE` (Lucide ISC, Feather MIT/Cole Bemis),
  both packaged into the JAR `META-INF/`.
- Standalone Python icon generator (`scripts/generate_icons.py`) replacing the
  external Node.js/npm-based generator toolchain; regenerates all SVGs, the
  `LucideIcon` enum, and `NOTICE` deterministically from an exact
  `lucide-static` version.
- `setAriaLabel(String)` / `getAriaLabel()` convenience methods on
  `LucideSvgIcon`.
- Maven Wrapper (`mvnw`) for reproducible builds.
- `RELEASE.md` documenting the Lucide sync and release procedure.

### Changed

- Synced icon set with `lucide-static` 1.61.0 (2,171 icons; added
  `circle-chevrons-down`, `circle-chevrons-left`, `circle-chevrons-right`,
  `circle-chevrons-up`).
- CI matrix excludes the unsupported JDK 17 × Vaadin 25 combination (Vaadin 25
  ships Java 21 bytecode); README documents the per-Vaadin Java requirement
  (Java 17 for Vaadin 24.x, Java 21 for Vaadin 25).
- Compiler release target lowered from Java 21 to **Java 17**, restoring
  compatibility with Vaadin 24 LTS / Spring Boot 3 on Java 17 runtimes.
- CI now tests against JDK 17 and 21 across Vaadin 24.2, 24.6, and 25.1.
- `pom.xml` project URL corrected to this repository; developer URL uses
  `https://`; hardcoded GPG key fingerprint removed from the POM and the
  release workflow.
- Generated SVG normalization cleaned up (no trailing whitespace artifacts;
  guaranteed LF endings and trailing newline).
- Restored `CHANGELOG.md` and `CONTRIBUTING.md`.
- `LucideSvgIcon` validates icon names (`^[a-z0-9-]+$`) and rejects
  invalid input with `IllegalArgumentException`.
- `LucideIconFactory` no longer keeps an unbounded in-memory map of SVG
  content; `getSvgContent()` reads straight from the classpath (the
  `cacheSize()` / `clearCache()` / `evict()` cache methods and their tests
  are gone).
- `LucideIconFactory` documentation reworked: the factory is stateless and
  the SVG content is handled entirely by the browser.

## [1.41.0] - 2026-09-06

### Changed

- Synced icon set with `lucide-static` 1.41.0 (2,066 icons).

## [1.28.0] - 2026-08-02

### Changed

- Synced icon set with `lucide-static` 1.28.0.

## [1.0.0] - Initial release

### Added

- `LucideIcon` enum, `LucideSvgIcon` component, and `LucideIconFactory`
  with bundled Lucide SVG assets.

[1.98.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.94.0...v1.98.0
[1.94.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.90.0...v1.94.0
[1.90.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.87.0...v1.90.0
[1.87.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.84.0...v1.87.0
[1.84.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.83.0...v1.84.0
[1.83.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.80.0...v1.83.0
[1.80.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.76.0...v1.80.0
[1.76.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.73.0...v1.76.0
[1.73.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.70.0...v1.73.0
[1.70.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.66.0...v1.70.0
[1.66.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.61.0...v1.66.0
[1.61.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.41.0...v1.61.0
[1.41.0]: https://github.com/dr0idbot/v-lucide-icons/compare/v1.28.0...v1.41.0
[1.28.0]: https://github.com/dr0idbot/v-lucide-icons/releases/tag/v1.28.0
[1.0.0]: https://github.com/dr0idbot/v-lucide-icons/releases/tag/v1.0.0
