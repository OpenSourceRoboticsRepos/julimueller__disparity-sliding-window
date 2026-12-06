# CLAUDE.md

## What this is
Disparity Sliding Window (DSW), Müller, Fregin, Dietmayer, IROS 2018 (arXiv 1805.06830): a real-time
object-proposal generator for stereo. For every valid disparity pixel the expected image size of an
object with fixed real-world size (pedestrian 0.60 m x 1.73 m) is read from a precomputed lookup table
(projection at that depth); the window is placed centred on the pixel, the step in x/y is adaptive
(Delta x object width/height, Delta ~0.3 for IoU >= 0.5) and a window is kept only if 6 sampled
disparities inside it are homogeneous (stddev < sigma, <= max_nans NaNs). Evaluated on KITTI
pedestrians (recall vs IoU / proposals per image, runtime 3-10 ms vs seconds for EdgeBoxes / Selective Search).

## Layout
- `include/disparity_sliding_window.h`, `src/disparity_sliding_window.cpp` -- the method
  (`initLookUpTable(tx, K, D, min_disp, max_disp, disp_step)`, `generate(disp CV_32FC1 with NaN = invalid, dst, hyps, tx)`).
- `src/disparity_sliding_window_python.cpp` + `pyboost_cv2_converter.cpp`, `python_conversions.cpp` -- Boost.Python module `dsw_python`
  (`DisparitySlidingWindowWrapper(...)`, `.initLookUpTable`, `.generate_py(disp, tx)` -> list of (x,y,w,h)).
- `src/disparity_sliding_window_test.cpp` -- KITTI demo (SGBM params, DSW params), GUI (`imshow`), hard-coded `/scratch/fs2/KITTI` paths.
- `python/dsw_test.py` -- same in Python 2 / OpenCV 2.4 (`cv2.StereoSGBM(...)` old API), GUI.

## Build (native)
OpenCV 2.4, Boost (python, iostreams, system), Python 2.7.
`mkdir build && cd build && cmake .. && make` -> `lib/` (libdisparity_sliding_window.so, dsw_python.so), `bin/`.
Gotchas: `pyboost_cvconverter.hpp` lacks `#include <iostream>`; `find_package(PythonLibs)` may pick Python 3 headers
(numpy `import_array` return error) -- force `-DPYTHON_INCLUDE_DIR/-DPYTHON_LIBRARY` to 2.7.
Note: `generate()` writes NaNs into its *input* disparity (`disparity_copy` shares the buffer), clone before reuse.

## Docker (replication)
- `Dockerfile` (ubuntu:16.04, OpenCV 2.4.9, Boost 1.58, py2 + py3.5 with opencv-contrib-python-headless 4.1.2.30 for baselines,
  EdgeBoxes model from opencv_extra 4.1.2).
- `docker/run_demo.sh` (default CMD): fetch KITTI subset -> Python wrapper smoke test -> `docker/dsw_kitti_eval.cpp`
  (headless C++ eval: recall@0.3/0.5/0.7, PPI, ms for Delta 0.1/0.3/0.5, sigma 1.0/0.1) -> `docker/baselines_eval.py`
  (EdgeBoxes delta 0.5/0.7/0.9, Selective Search k 200/500) -> `docker/compare.py` (table vs paper, `[demo] RESULT: PASS|FAIL`).
- `docker/fetch_kitti_subset.py`: public KITTI object labels/calib zips + selected image_2/image_3 PNGs via HTTP range requests.

```
docker build --progress=plain -t osrr/julimueller__disparity-sliding-window:demo .
docker run --rm --cpus=3 -v $PWD/cache:/data osrr/julimueller__disparity-sliding-window:demo   # N_FRAMES=100 N_SS=30
```
CPU only; no GPU needed.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/julimueller__disparity-sliding-window:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/julimueller__disparity-sliding-window:demo osrr/julimueller__disparity-sliding-window:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
