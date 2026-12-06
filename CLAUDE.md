# CLAUDE.md

## What this is

Fields2Cover (Mier, Valente, de Bruin, RAL 2023, "Fields2Cover: An Open-Source
Coverage Path Planning Library for Unmanned Agricultural Vehicles") is a C++17
library with SWIG Python bindings for coverage path planning (CPP) of
agricultural fields. The pipeline is modular:

1. **Headland generator** (`src/fields2cover/headland_generator`): `ConstHL`
   (constant-width inward buffer), plus newer `ReqHL`/corridor variants.
2. **Swath generator** (`swath_generator/brute_force.cpp`): brute force over the
   swath angle (1 deg step, `std::execution::par_unseq`), optimising an SG
   objective: `NSwath`, `SwathLength`, `FieldCoverage`, `Overlaps`, ...
   (`objectives/sg_obj`).
3. **Route planner** (`route_planning`): Boustrophedon, Snake, Spiral(n),
   Custom order, and an OR-tools based `RoutePlannerBase` for multi-cell fields.
4. **Path planner** (`path_planning`): connects swaths with Dubins, Dubins-CC,
   Reeds-Shepp, Reeds-Shepp-HC turns (`PathPlanning::planPath`).
5. Decomposition (trapezoidal / boustrophedon) for non-convex fields, types
   (`types/`: Point, Cell(s), Swath(s), Route, Path, Robot, Field), utils
   (Parser for GML/JSON/WKT, Transform to UTM via GDAL, Visualizer via
   matplot++/gnuplot, Random field generator).

Top-level header: `include/fields2cover.h`; one-call API `f2c::planCovPath`.
Bundled data: `data/` (test1.xml GML field, json/geojson fields, ee_field_130.wkt).

The checked-out commit (070ee81, Oct 2026, "v2.x") is much newer than the
paper (Feb 2023, v1.x API: e.g. `F2CRobot(width, cov_width)` + separate
`setMinTurningRadius`, the same module names). The paper experiments are
re-implemented on the current API in `docker/experiments/paper_experiments.py`.

## Build

Dependencies: GDAL, GEOS, OR-tools (C++ release tarball), Eigen, Boost, TBB,
tinyxml2, nlohmann-json, gnuplot, SWIG + Python dev, GTest.

```bash
mkdir build && cd build
cmake -DBUILD_PYTHON=ON -DBUILD_TUTORIALS=ON -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Release ..
make -j3 && make install
ctest --test-dir tests -j3          # C++ gtest suite (needs gnuplot found)
pytest tests/python                  # Python bindings
```

Tutorials: `tutorials/*.cpp` (built into `build/tutorials/`) and
`tutorials/python/*.py`, numbered 1..8 + quick_start; they write PNGs into the
current directory.

## Docker (replication)

- `Dockerfile` (upstream, untouched): `ghcr.io/osgeo/gdal:ubuntu-small-3.13.1`
  (Ubuntu 26.04, Python 3.14) + OR-tools 9.9 + build/install. Works as is.
- `docker/Dockerfile.demo`: layered on the upstream image; builds tutorials,
  sets `PYTHONPATH=/usr/local/lib/python3.14/site-packages` (upstream installs
  the SWIG module where Ubuntu's python3 does not look) and `GNUTERM=dumb`
  (otherwise each `Visualizer::show()` blocks ~1 min without a display).
- `docker/run_demo.sh` (default CMD): ctest, pytest, all C++/Python
  tutorials, then the paper experiments; prints `[demo] RESULT: PASS|FAIL`.
  Env: `F2C_QUICK=1` (reduced experiments), `SKIP_TESTS=1`, `OUT=/results`.
- `docker/experiments/paper_experiments.py`: Table II / Fig. 3 / Fig. 4
  analogues on 38 synthetic convex fields (Nilsson's benchmark fields used
  in the paper are not redistributed); writes CSV/PNG/summary.txt.

```bash
docker build -t osrr/fields2cover__fields2cover:upstream .
docker build -f docker/Dockerfile.demo -t osrr/fields2cover__fields2cover:demo .
docker run --rm --cpus=3 -v "$PWD/results:/results" osrr/fields2cover__fields2cover:demo
```

CPU only, no GPU, no ROS (the ROS wrappers live in separate repositories).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/fields2cover__fields2cover:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/fields2cover__fields2cover:demo osrr/fields2cover__fields2cover:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
