# Lane Detection with Classical Machine Vision

Lane detection using only classical computer vision (OpenCV) — no deep learning.

## Versions
- `MV18_lane.ipynb` — HSV color mask + Canny edges + contours, fitted on the Udacity CarND dataset
- `MV19_warning.ipynb` — lane-departure warning based on lane-center offset
- `MV20_birdeye.ipynb` — bird's-eye warp (`warpPerspective`), sliding-window search, quadratic curve fit, green lane surface
- `MV21_live.ipynb` — live camera version (`VideoCapture(0)`)

## Results
![Bird-eye result](birdeye_result.jpg)
![Departure warning](warning_result.jpg)

## Dataset
Udacity CarND – Finding Lane Lines: https://github.com/udacity/CarND-LaneLines-P1

## Run
Open a notebook in Jupyter and run cells in order. Requirements: Python, OpenCV, NumPy, Matplotlib.
