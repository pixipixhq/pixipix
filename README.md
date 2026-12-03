<p align="center">
  <img src="https://raw.githubusercontent.com/pixipixhq/pixipix/main/assets/brand/pixipix-logo.png" alt="PixiPix logo" width="400">
</p>

<p align="center">
  <a href="https://github.com/pixipixhq/pixipix/actions/workflows/main-ci.yml?query=branch%3Amain">
    <img src="https://github.com/pixipixhq/pixipix/actions/workflows/main-ci.yml/badge.svg?branch=main&amp;event=push" alt="Main CI">
  </a>
  <img src="https://img.shields.io/pypi/v/pixipix.svg" alt="PyPI version">
  <img src="https://img.shields.io/badge/python%20%28source%29-3.12%20to%203.14-18181b" alt="Source supports Python 3.12 to 3.14">
  <img src="https://img.shields.io/github/stars/pixipixhq/pixipix?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/badge/license-Apache%202.0-64748b" alt="Apache 2.0 license">
</p>

<p align="center"><strong>Tiny poses in. Tidy pixels out.</strong></p>

PixiPix turns a PNG source sheet into separate, consistently scaled pixel-art frames.
It extracts connected shapes, converts configured blocks of image pixels into true
logical pixels, and aligns every frame on a fixed-size transparent canvas. It runs
locally, with deterministic output in supported, verified environments.

PixiPix is content- and source-agnostic. It does not recognize subjects, infer what a
frame depicts, or care how a source sheet was created. Hand-drawn, rendered, scanned,
exported, procedurally generated, and AI-generated raster inputs are all processed
identically.

> **Note:**
> PixiPix is actively developed. Future releases will expand the pipeline while
> preserving documented stable behavior.

## See the result

Pixi, the PixiPix mascot, demonstrates the complete pipeline on a multi-frame
source sheet:

```text
inspect → extract → scale → pixelize → align
```

Pixi and its derived images are **reserved artwork**, not Apache-licensed sample assets.
See the [asset rights](https://github.com/pixipixhq/pixipix/blob/main/ASSET-LICENSES.md)
and [showcase configuration](https://github.com/pixipixhq/pixipix/tree/main/examples/pixi-demo).
For artwork you can reuse, try the [Apache-licensed geometric example](#try-a-reusable-example).

## Requirements

- CPython 3.12–3.14 for the current source checkout
- Python 3.12 for the published PixiPix 0.2.0 package
- PNG source images

PixiPix performs no network requests, telemetry, cloud uploads, or AI inference.

## Install

The published [PyPI package](https://pypi.org/project/pixipix/) (0.2.0) requires
Python 3.12. Support for 3.13 and 3.14 is available from the
[source checkout](#development) pending a new release. Install the published package
in a Python 3.12 environment:

```bash
pip install pixipix
pixipix --help
```

For an isolated environment, create and activate a virtual environment before
installing with pip. Or use [uv](https://docs.astral.sh/uv/) to install PixiPix as an
isolated command-line tool with Python 3.12:

```bash
uv tool install --python 3.12 pixipix
pixipix --help
```

See [Development](#development) for source and contributor setup.

## Try a reusable example

The [geometric example](https://github.com/pixipixhq/pixipix/tree/ae0e79756f09b1d119861cd8697909f8a58856f6/examples/geometric-demo)
contains two tiny robots made from rectangles. Its source, configuration, and
resulting frames are **Apache-2.0 licensed** and may be reused under that license.

Download its [source.png](https://raw.githubusercontent.com/pixipixhq/pixipix/ae0e79756f09b1d119861cd8697909f8a58856f6/examples/geometric-demo/source.png)
and [pixipix.toml](https://raw.githubusercontent.com/pixipixhq/pixipix/ae0e79756f09b1d119861cd8697909f8a58856f6/examples/geometric-demo/pixipix.toml)
into one directory. After installing PixiPix, run these commands there:

```bash
pixipix inspect source.png --config pixipix.toml
pixipix run source.png --config pixipix.toml --output build/geometric-demo
```

Open `build/geometric-demo/align/frames/`: `idle.png` and `signal.png` are each
4×4 RGBA pixels. The other stage directories and their `stage.json` files let you
inspect each step. See the example's
[license and provenance](https://github.com/pixipixhq/pixipix/blob/ae0e79756f09b1d119861cd8697909f8a58856f6/examples/geometric-demo/README.md#license-and-provenance).

## Quick start

For your own two-component source sheet, create `pixipix.toml` and adjust the
settings to match your artwork:

```toml
[project]
name = "sprite-source"
strict = true

[resources]
max_aggregate_input_pixels = 50000000
max_aggregate_output_pixels = 60000000
max_modeled_peak_live_bytes = 1000000000

[source]
format = "png"
expected_components = 2

[background]
mode = "alpha"
alpha_threshold = 8

[extract]
connectivity = 8
minimum_area = 4
maximum_area = 10000
padding = 1
row_tolerance = 2

[frames]
names = ["frame-a", "frame-b"]

[scale]
mode = "reference-frame-width"
reference_frame = "frame-a"
target_size = 24

[pixelize]
source_cell_size = 6
representative = "alpha-weighted-majority"
alpha_policy = "binary"
alpha_threshold = 128
remainder_policy = "pad-transparent"

[output]
frame_width = 48
frame_height = 48
anchor = "bottom-center"
baseline_y = 44
clip_policy = "error"

[frame_offsets.frame-b]
dx = 2
dy = -1
```

Inspect the source without writing files:

```bash
pixipix inspect source.png --config pixipix.toml
```

Run every stage and write the results to one directory:

```bash
pixipix run source.png \
  --config pixipix.toml \
  --output build/run
```

The individual stage commands remain supported when a stage-by-stage workflow is useful:

```bash
pixipix extract source.png \
  --config pixipix.toml \
  --output build/extracted

pixipix scale build/extracted \
  --config pixipix.toml \
  --output build/scaled

pixipix pixelize build/scaled \
  --config pixipix.toml \
  --output build/pixelized

pixipix align build/pixelized \
  --config pixipix.toml \
  --output build/aligned
```

The accepted component count must match both `source.expected_components` and the
number of configured frame names. PixiPix fails instead of guessing when they differ.

## Commands

### `pixipix run`

```text
pixipix run INPUT --config CONFIG --output OUTPUT [--force]
```

Executes the complete pipeline in the fixed order Extract → Scale →
Pixelize → Align. The output root retains unchanged, inspectable `extract/`, `scale/`,
`pixelize/`, and `align/` stage artifacts. PixiPix builds the complete run in a temporary
sibling and publishes the requested root only after every stage succeeds. Stage warnings
are printed once in their stored order, and failures retain the documented error and
exit-code semantics.

### `pixipix inspect`

```text
pixipix inspect INPUT --config CONFIG
```

Reports deterministic facts including:

- source dimensions, input mode, and alpha presence
- normalized RGBA mode
- selected background behavior and foreground bounds
- candidate, accepted, and rejected components
- component bounds, areas, rejection reasons, and deterministic order
- configured frame-name assignments when counts match
- configured source cell size when present

`inspect` never infers a source cell size and does not write output artifacts.

### `pixipix extract`

```text
pixipix extract INPUT --config CONFIG --output OUTPUT [--force] [--show-warnings]
```

Writes one RGBA PNG per accepted component plus versioned `stage.json` metadata. The
output is staged and validated before it is published.

### `pixipix scale`

```text
pixipix scale INPUT_DIR --config CONFIG --output OUTPUT [--force] [--show-warnings]
```

Consumes a valid extraction-stage directory and applies one global scale factor to
every frame in source pixel space. Reference modes derive the factor from one named
frame and set its configured width or height target exactly. Optional, explicit
per-frame multipliers are recorded and always produce warnings. Scaling preserves
transparent edges without dark fringing.

### `pixipix pixelize`

```text
pixipix pixelize INPUT_DIR --config CONFIG --output OUTPUT [--force] [--show-warnings]
```

Consumes a valid scale-stage directory and emits one logical RGBA pixel per configured
source cell. The grid is anchored at bottom-left: incomplete space belongs to the top
and right edges. Output is always at 1× logical resolution and is not aligned,
palette-locked, or packed.

### `pixipix align`

```text
pixipix align INPUT_DIR --config CONFIG --output OUTPUT [--force] [--show-warnings]
```

Consumes valid pixelize-stage output and places every logical RGBA frame on the same
configured transparent-black canvas. Alignment copies visible pixels exactly; it never
resizes, resamples, recolors, or changes alpha. Placement, per-edge overflow, and visible
source/destination rectangles are recorded in versioned metadata.

### Warnings and automation

Successful write-stage warnings are printed to stderr while the existing success message remains
on stdout. By default, each command prints only warnings created by that stage; pass
`--show-warnings` to include the complete inherited warning history in stored order.
`stage.json` remains the structured source of truth for warning data.

`pixipix run` prints the complete warning history produced by its four-stage operation
once, in the final stored order. It does not reinterpret or duplicate stage warnings.

Warnings do not turn a successful command into a failure: exit code `0` remains the
authoritative success signal. Scripts that treat any stderr output as failure may need
adjustment.

### Other commands

```bash
pixipix --help
pixipix version
python -m pixipix
```

## Configuration reference

PixiPix parses TOML strictly. Unknown keys, unsupported sections, invalid values,
duplicate names, unsafe filenames, and inconsistent counts are configuration errors.

### Aggregate resource policy

```toml
[resources]
max_aggregate_input_pixels = 50000000
max_aggregate_output_pixels = 60000000
max_modeled_peak_live_bytes = 1000000000
```

These are the defaults. Each value must be a positive integer. The fixed absolute caps
are:

| Key                           |       Default |  Absolute cap |
| ----------------------------- | ------------: | ------------: |
| `max_aggregate_input_pixels`  |    50,000,000 |   150,000,000 |
| `max_aggregate_output_pixels` |    60,000,000 |   160,000,000 |
| `max_modeled_peak_live_bytes` | 1,000,000,000 | 2,000,000,000 |

The exact cap is accepted; cap plus one is rejected as invalid configuration. Budgets
may be lowered for more constrained execution environments or raised within the caps
when the environment can support the workload. Raising a budget does not guarantee
safety or success on a particular host.

For each write stage, aggregate input and output pixels are the sums across all frames.
Modeled peak live bytes is a deterministic projection under PixiPix's explicit-buffer
model. It is not total process RSS, does not include every allocator or library
overhead, and actual process memory may be higher.

Individual-image guards and aggregate guards are independent. The 16,777,216-pixel
individual-image ceiling is a defensive limit, not a promise that every image at that
size is supported on every host. A valid workload that exceeds an aggregate budget
fails as a processing error with exit code `1`. An invalid `[resources]` configuration
fails with exit code `2`. Resource refusal publishes nothing and does not mutate an
existing output.

Resolved resource defaults and explicit values participate in effective configuration
identity. Run every stage in a lineage with one consistent resource policy; if policies
differ, regenerate the mixed-policy lineage with the same configuration throughout.

### Source limits

```toml
[source]
format = "png"             # only png is supported
expected_components = 2    # optional, but recommended
max_width = 4096
max_height = 4096
max_pixels = 16777216
max_components = 128
```

The limits are checked before expensive image allocations where possible.
`max_pixels` has a fixed ceiling of 16,777,216 pixels, and `max_components` may not
exceed `max_pixels`; configuration cannot silently disable those resource bounds.
RGB, RGBA, indexed, grayscale, and grayscale-alpha PNGs are accepted and normalized to
an owned `uint8` RGBA buffer. Malformed, truncated, and decoder-limit inputs fail as
unsupported input.

### Background modes

Transparent source:

```toml
[background]
mode = "alpha"
alpha_threshold = 8
```

Known solid color:

```toml
[background]
mode = "explicit-color"
color = "#f4e46a"
tolerance = 0.02
alpha_threshold = 8
```

Color sampled from all four corners:

```toml
[background]
mode = "corner-color"
tolerance = 0.02
alpha_threshold = 8
sample_corners = true
```

Color modes compare each channel against `tolerance`, a normalized value from `0.0`
through `1.0`. Six-digit colors compare RGB; eight-digit colors compare RGBA. Corner
mode compares RGBA samples and fails if the corners disagree beyond tolerance. Pixels
below `alpha_threshold` are always background.

### Extraction

```toml
[extract]
connectivity = 8     # 4 or 8
minimum_area = 4
maximum_area = 10000 # optional
padding = 1
row_tolerance = 2
```

Components smaller than `minimum_area` or larger than `maximum_area` remain visible in
inspection and stage metadata as rejected components.

Accepted components are ordered deterministically into reading-order rows.
`row_tolerance` sets how far a component's top coordinate may differ from an existing
row and still join it, inclusive.

### Frame names

```toml
[frames]
names = ["frame-a", "frame-b"]
```

Names are preserved unchanged in metadata and assigned only after deterministic
ordering and count validation. Path separators, traversal and absolute-path syntax,
controls, surrounding whitespace, trailing dots, Windows-reserved basenames, and
overlong filenames are rejected. Filename normalization is deterministic, and
normalized filenames must remain unique even on case-insensitive filesystems.

### Global scale

Choose exactly one scale mode:

```toml
[scale]
mode = "explicit-factor"
factor = 0.75
```

```toml
[scale]
mode = "reference-frame-width" # or reference-frame-height
reference_frame = "frame-a"
target_size = 24                # logical pixels
```

Reference modes require `pixelize.source_cell_size` and give the reference frame the
configured logical target exactly. All other dimensions use the same factor; non-empty
dimensions remain at least one source pixel. A reference frame cannot have an override.
An exceptional non-reference correction is explicit and warned:

```toml
[frame_overrides.frame-b]
scale_multiplier = 0.96
```

PixiPix never infers or suggests per-frame normalization.

### Logical pixelization

```toml
[pixelize]
source_cell_size = 6
representative = "alpha-weighted-majority"
alpha_policy = "binary"
alpha_threshold = 128
remainder_policy = "pad-transparent"
```

`source_cell_size` is required by `pixelize` and by reference scaling. Representative
strategies are exact RGBA `majority`, locked `center` sampling, and the default
`alpha-weighted-majority`, which ignores transparent RGB and weights visible RGB groups
by alpha. Ties resolve deterministically. Alpha is either `binary` at the configured
inclusive threshold or explicitly `preserve`d as the selected-color opacity.

Remainder policies are `pad-transparent` (minimal top/right transparent-black padding),
`error`, and `crop-with-warning` (top/right incomplete strips only). Cropping that would
reduce a non-empty frame to zero dimensions is rejected.

To compare sampling recipes for thin accents, keep the final logical dimensions
fixed. A resize can mix a narrow stroke into its surroundings before pixelization.
Center sampling can retain the original color when the stroke crosses the sample,
but moving the artwork by one source pixel can make it miss. Majority sampling can
choose the surrounding color when it dominates the cell. Inspect the intermediate
scaled frame and preview the pixelized output at gameplay size before adjusting
alignment, which cannot recover discarded detail.

### Fixed-canvas alignment

```toml
[output]
frame_width = 48
frame_height = 48
anchor = "bottom-center"
baseline_y = 44
clip_policy = "error"

[frame_offsets.frame-b]
dx = 2
dy = -1
```

`frame_width`, `frame_height`, and `anchor` are required by `align`. Supported anchors
are `top-left`, `top-center`, `top-right`, `center-left`, `center`, `center-right`,
`bottom-left`, `bottom-center`, and `bottom-right`.

Canvas coordinates use a top-left origin and refer to pixel boundaries. For bottom
anchors, `baseline_y` is the boundary where the input frame's bottom edge lands before
offsets; it defaults to `frame_height` and may range from zero through `frame_height`,
inclusive. Non-bottom anchors reject `baseline_y`.

Center placement is exact when the difference between canvas and input size is even.
An odd difference leaves the extra transparent pixel on the right or bottom, including
when an input is larger than its canvas.

Explicit integer frame offsets apply after anchor placement. A declared offset must
change at least one axis; `{dx = 0, dy = 0}` is rejected during configuration validation,
and every valid declared offset contributes one deterministic alignment warning when
alignment metadata is published.

Clipping is evaluated after offsets. Policies are:

- `error` (default): aggregate every clipped frame and publish nothing
- `warn`: publish, record findings, and add one warning per clipped frame
- `allow`: publish and record findings without clipping warnings

All policies retain exact `leftOverflow`, `topOverflow`, `rightOverflow`, and
`bottomOverflow` counts. Metadata also records visible source and destination rectangles
as `x`, `y`, `width`, and `height`; every empty rectangle uses the canonical all-zero
representation.

## Output

```text
build/extracted/
├── .pixipix-output
├── frames/
│   ├── frame-a.png
│   └── frame-b.png
└── stage.json

build/scaled/
├── .pixipix-output
├── frames/
│   ├── frame-a.png
│   └── frame-b.png
└── stage.json

build/pixelized/
├── .pixipix-output
├── frames/
│   ├── frame-a.png
│   └── frame-b.png
└── stage.json

build/aligned/
├── .pixipix-output
├── frames/
│   ├── frame-a.png
│   └── frame-b.png
└── stage.json
```

`stage.json` records:

- schema and PixiPix versions
- exact-source and effective-configuration SHA-256 hashes
- normalized source and background-removal facts
- candidate, accepted, and rejected components
- ordered frame names and relative paths
- original and padded source bounds
- component areas and deterministic source order
- warnings and successful status

Public artifacts contain no timestamps, absolute machine paths, or temporary paths.
Scale metadata records prior-stage identity, config hashes, the shared global factor,
reference measurements, overrides, effective frame factors, dimensions, and warnings.
Pixelize metadata records prior-stage identity, the bottom-left grid origin, cell size,
selection and alpha policies, per-frame top/right padding or crop, logical dimensions,
and warnings. Align metadata records the canvas, anchor, configured/effective baseline,
clipping policy, offsets, final placement, exact overflow, explicit visible rectangles,
and warnings. Frame order always comes from `stage.json`, never directory enumeration.

## Output safety

PixiPix does not merge new files into stale output:

- a non-empty output directory is rejected by default
- an existing empty output directory is safely replaced without requiring `--force`
- `--force` replaces only output with a valid ownership marker plus a coherent,
  successful `stage.json` contract and all referenced RGBA PNG frames
- unowned directories, symlink targets, and untrusted symlink parents are not
  destructively replaced; the root-owned standard `/tmp` alias is supported
- output is built in a temporary sibling directory
- a previous owned output is restored if atomic publication fails where practical

A whole-pipeline run adds only a narrow `.pixipix-run` ownership marker at its root and
contains the four authoritative stage directories. Run replacement validates that marker,
the complete stage set, every owned stage tree, and their configuration lineage. A failed
stage never publishes a partial requested run root, and an existing valid run remains
untouched.

## Determinism

Within a supported, verified PixiPix execution environment, the same input, the same
effective configuration, and the same PixiPix version produce the same artifact bytes,
the same metadata, and the same warning order. The tracked parity authority records the
Python, dependency, and platform environment in which this byte-level contract is
verified. Cross-platform byte equality is not claimed unless it is separately
established by an explicit parity authority.

Ordinary CPython 3.13/3.14 support does not extend byte-identical certification.
The exact-byte reference remains CPython 3.12.12 on macOS arm64 with the recorded
dependency versions. Portable tests check functional behavior on other runtimes;
they do not certify identical bytes across Python versions or operating systems.

Concretely:

- component discovery, ordering, and frame assignment are fully deterministic
- rounding and tie-breaking follow fixed rules rather than platform or library defaults
- JSON uses sorted keys, two-space indentation, UTF-8, finite numbers, Unix-style
  relative paths, and exactly one trailing newline
- PNG output is RGBA, excludes source metadata, uses explicit compression settings,
  and zeroes RGB channels for fully transparent pixels
- `scale` followed by `pixelize` is the canonical path

Determinism is enforced by a tracked parity suite covering CLI output, warnings,
metadata, PNG bytes, and output tree hashes.

## Exit codes

| Code | Meaning                        |
| ---: | ------------------------------ |
|  `0` | Success                        |
|  `1` | Processing or output failure   |
|  `2` | Configuration failure          |
|  `3` | Unsupported or malformed input |
|  `4` | Unexpected internal error      |

Expected domain failures do not print tracebacks.

## Current limitations

- one PNG source sheet per command
- strict configuration and one shared scale factor per extracted sheet
- component filtering by minimum and optional maximum area
- explicit source-cell size; no source-cell inference or automatic frame normalization
- explicit fixed canvas and placement; no automatic canvas, anchor, baseline, or offset
  inference
- no palette processing, recoloring, atlas packing, manifest reporting, animation
  generation, or editor integration
- no caching, resume, concurrency, stage skipping, or configurable workflow graph

## Development

The current source supports standard CPython 3.12, 3.13, and 3.14.
[uv](https://docs.astral.sh/uv/) defaults to Python 3.12 from `.python-version`.
Clone the repository and create the locked environment:

```bash
git clone https://github.com/pixipixhq/pixipix.git
cd pixipix
uv sync --locked --all-groups
uv run pixipix --help
```

To use Python 3.14 (or substitute `3.13`), select it explicitly for both setup and
commands:

```bash
uv sync --locked --all-groups --python 3.14
uv run --python 3.14 pixipix --help
```

When running the examples from this checkout, use `uv run pixipix` in place of
`pixipix`, adding `--python 3.14` after `uv run` when selecting that interpreter.

To build and install a local wheel:

```bash
uv build
uv tool install dist/pixipix-0.2.0-py3-none-any.whl
pixipix --help
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for contributor setup, project conventions,
fixture requirements, and the full verification workflow.

PixiPix is licensed under the
[Apache License 2.0](https://github.com/pixipixhq/pixipix/blob/main/LICENSE).
