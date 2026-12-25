# BoundaryJoinReceipt

[配布ZIPをダウンロード](./BoundaryJoinReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`）

Free offline CLI for reviewing a point-to-region spatial assignment
migration. Detect changes in outer/hole boundary inclusion, lost matches,
overlaps, and first-assignment priority. Preserve selected old points and
explicitly protected candidate points, while searching only authorized
candidate boundary modes and priority orders. Exact integer rectangular
geometry; actual GEOS predicate checks and optional GDAL OGR point-CSV
readback. No live map, location service, private addresses or network.

## Why

Two neighboring rectangular service areas may share an edge. Changing a
spatial join from Contains to Covers includes points on the shared boundary
in both areas, while an application expecting a single result may silently
choose whichever area comes first. The inside of a polygon hole is outside
that region; its boundary is part of the polygon boundary. A changed region
outline can also lose a previously assigned point, independent of predicates.

For example, take two rectangles [0,0,4,4] and [4,0,8,4].
Point (4,2) is not strictly contained by either, but is covered by both.
An inclusive rule produces two matches; an interior-only rule produces zero.
A priority change does not change the match set, but can change the selected
first region. For a polygon with a hole [2,2,4,4] inside [0,0,6,6],
point (2,3) is on a hole boundary; (3,3) is in the hole itself.
GEOS 3.13.1 confirms Contains=false, Covers=true for the former and both
false for the latter.

Changing just one area's boundary policy can fix selected points but break
other points. This tool treats their desired observations together.

## Run

Python 3.10+ standard library for the core CLI. Native GEOS verification
requires a trusted, installed GEOS 3.13.1 C library discoverable as geos_c.
Optional point CSV import verification requires installed Python GDAL 3.10.3
bindings linked to GEOS 3.13.1. No installation or downloads are done
automatically. Native checks use only generated synthetic geometries.

    python boundary_join.py plan examples/shared-border/contract.json --output proposal.json
    python boundary_join.py check examples/shared-border/contract.json proposal.json --csv assignments.csv
    python native_check.py examples/shared-border/contract.json proposal.json

With GDAL Python bindings:

    python ogr_check.py examples/shared-border/contract.json proposal.json --csv assignments.csv

plan prints a receipt and creates a new proposal only if feasible. check
re-runs the complete deterministic search, verifies exact proposal equality
and optionally exports point-assignment CSV. native_check independently
invokes actual GEOS Contains/Covers/Intersects/Touches and reverse
Within/CoveredBy predicates, then derives the declared assignment policy
from native results. ogr_check additionally exercises actual OGR predicates
and reopens the exact checked CSV via the GDAL CSV driver as point geometry.
If no proposal is supplied, either native checker verifies old and candidate
only (including hold cases); a supplied CSV requires a checked proposal.
With a proposal but no explicit CSV path, ogr_check imports the generated
proposal CSV bytes in isolation.

Exit codes 0 ready/checked/native match; 1 validation, I/O or native error;
2 hold (plan only). Existing output files and symlinks are not overwritten.

## Contract

Complete synthetic JSON examples are in examples/. The top-level fields
are exactly profile, old, candidate, mode_choices, priority_choices, points.

- profile: geos-3.13.1-integer-rectangular-boundary-v1.
- old / candidate: objects with regions and priority arrays. Each region
  is {"id":"r0","shell":[0,0,6,6],"holes":[[2,2,4,4]],"mode":"inclusive"}.
  Every rectangle is [xmin,ymin,xmax,ymax], integer coordinates within
  -100000..100000, positive width/height. Up to 8 regions per layout with
  unique stable IDs; the region-ID sets must agree across layouts but
  geometries can differ. Up to 3 rectangular holes per region, strictly
  inside the shell and pairwise disjoint without touching. Regions
  themselves may overlap or share boundaries. Region mode is interior
  or inclusive. priority is an explicit permutation of all region IDs,
  first meaning highest assignment precedence.
- mode_choices: object mapping every candidate region ID to the allowed
  mode list, 1–2 unique modes including the candidate setting.
- priority_choices: 1–8 unique region-ID permutations, including the
  candidate order.
- points: 1–80 objects, each exactly id, xy (two bounded integers),
  preserve (old or candidate), observe (assigned, set or ordered).
  Point IDs are unique; different IDs may have the same coordinates.
  At least one point must preserve old. Every candidate-preservation point
  protects that point's candidate observation, rather than automatically
  migrating everything to the old system.

All IDs are ASCII letters/digits/underscore/hyphen, start with a letter,
length 1–32. Input must be UTF-8 JSON, <=256,000 bytes, exact fields, no
duplicate keys or nonfinite values. Full authorized grid <=2048.

## Geometry and observations

A point relation to each region is one of interior, outer_boundary,
hole_boundary, hole_interior or outside. Interior mode matches only
interior (GEOS Contains). Inclusive matches interior and both boundary
classes (GEOS Covers; Intersects is equivalent in this restricted
point-polygon case). Points inside holes do not match. No arbitrary
geometry tolerance or buffer is applied.

All matches are ordered by the explicit priority permutation, with
assigned equal to the first matching region (null for none). Counts
above one are ambiguous; no hidden fallback or deduplication discards
the full match list.

| Observation | Required equality to the specified old/candidate side |
|---|---|
| assigned | First assignment ID or null only |
| set | Complete unordered set of matching region IDs |
| ordered | Complete ordered list of matching region IDs |

Each point independently specifies its observation and protected
reference side. The receipt retains full old, original candidate and
observed relations/ordered matches/set/assignment/count, lost/gained
matches and assignment changes, even when not selected for equality.
A set match may still have a different first assignment; an assigned
match may still hide extra/removed alternatives. Inspect both before
using a proposal.

## Optimization and output

Geometry and point coordinates are fixed. Enumerate every allowed
candidate mode vector and priority permutation. Cost is one per region
mode changed and one if the complete priority setting is changed;
a reordering counts as a single declared setting change regardless of
permutation distance. Minimize cost among configurations meeting all
point contracts; ties use the mode vector (region IDs sorted), then
priority permutation, lexicographically. All authorized, feasible and
minimum-cost counts are reported. Hold means no feasible configuration
in exactly this finite set, not a proof that geometry editing cannot
solve it.

Proposal contains selected settings, point assignments, contract hash
and CSV SHA-256. Verification recomputes the exact proposal before
exporting. The new CSV has stable row order, point_id, x, y, assigned
(empty means unmatched), match_count, matches (priority ordered IDs
separated by |), interior, outer_boundary, hole_boundary and hole_interior
(sorted IDs separated by |). Coordinates are abstract planar units, not
longitude/latitude and no CRS is assigned. The OGR witness loads a
temporary copy of the exact bytes with X/Y geometry-column configuration
and checks every point coordinate and all fields; it does not access a
user's other files or make a GeoJSON georeferencing promise.

SHA-256 binds canonical JSON and exported bytes for exact rechecking; it
is not a digital signature or authority grant.

## Scope

Nonempty 2D integer planar points, axis-aligned positive-area rectangular
shells, strictly separated interior rectangular holes. No geographic
coordinate transform, axis-order conversion, topology reconstruction,
self-intersections, touching/overlapping holes, multipolygons, holes inside
holes, curved geometry, near-boundary floating tolerances, snapping,
buffering, Z/time, spatial index, source file import, arbitrary SQL/geometry,
live routing or actual address/parcel data. No automatic geometry edits.
The priority join is this tool's explicit policy built from actual native
predicates, not a claim about a GIS product's default spatial join.
Other GEOS/GDAL versions/platforms, actual datasets, business demand,
performance and patentability are not validated/claimed.

## Primary sources and difference

- [GEOS documentation](https://libgeos.org/): OGC Simple Features model
  and predicate support.
- [GEOS geometry predicates](https://libgeos.org/doxygen/classgeos_1_1geom_1_1Geometry.html)
  and [C API reference](https://libgeos.org/doxygen/geos__c_8h.html):
  distinction of Contains and Covers, Touches, Intersects, reverse
  membership; the specific 3.13.1 implementation was tested directly.
- [GEOS C API programming guide](https://libgeos.org/usage/c_api/):
  context, WKT geometry and resource lifecycle.
- [GDAL OGRGeometry](https://gdal.org/en/stable/doxygen/classOGRGeometry.html):
  GEOS-backed predicates; [CSV driver](https://gdal.org/en/stable/drivers/vector/csv.html):
  X/Y field geometry import.
- GEOS and GDAL already provide the underlying geometry predicates, and
  spatial joins and GIS analysis can use them directly. This project adds
  paired point-level migration contracts, candidate-side protections,
  explicit boundary/priority setting optimization and exact CSV readback.
  It is not a replacement for GEOS/GDAL.
- Existing portfolio RingWindingReceipt concerns shapefile polygon ring
  winding; WmsPixelReceipt concerns WMS axis order and pixel positions;
  PointReceipt concerns PowerPoint chart caches. The new work targets
  planar point membership and ambiguous assignment choices.

No GEOS or GDAL project source is copied into this MIT-licensed project.
Native libraries retain their own licensing.

## Verification

Independent oracle uses exact rational ray intersections and segment
collinearity rather than the application's rectangular bounds conditions.
Enumerates every allowed mode/priority configuration, checks feasibility,
minimum cost, optimum count and tie selection. Dense small rectangles
and rectangular holes cover shell/hole boundaries, interiors and exteriors.
Actual GEOS 3.13.1 verifies every geometric pair; assignments over each
allowed configuration are compared with the independent model from native
relation matrices. The 36 example packs exercise CLI/check/CSV/native
paths; the optional OGR suite verifies all example pairs via actual OGR
and imports the 24 ready point CSVs with all fields and coordinates.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py

Regenerate examples in a fresh extraction.

    mv examples examples-original
    python -B tests/fixtures.py

If the GDAL bindings are installed in a different Python, use that executable:

    /usr/bin/python3 -B tests/ogr_fixtures.py
    diff -r examples-original examples

Linux Python 3.12 and 3.13 with GEOS 3.13.1 tested. GDAL 3.10.3 Python
bindings are installed only in tested system Python 3.13, not the primary
Python 3.12 environment; OGR results are generated with the system runtime.
Reports in verification/ are deterministic. All examples are synthetic.
